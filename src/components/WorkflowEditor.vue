<template>
  <div class="workflow-editor">
    <h1>Workflow Editor</h1>
    <button @click="showAddTaskOptions">Add Task</button>

    <div v-if="showOptions" class="add-task-options">
      <button @click="addTask('INLINE')">INLINE Task</button>
      <button @click="addTask('HTTP')">HTTP Task</button>
      <button @click="addTask('SIMPLE')">SIMPLE Task</button>
    </div>

    <div class="workflow-diagram">
      <!-- This is where your workflow diagram will be rendered -->
      <div
        v-for="(task, index) in tasks"
        :key="task.id"
        class="task-block"
        :class="{ selected: selectedTask && selectedTask.id === task.id }"
        @click="selectTask(task)"
      >
        {{ task.name }} ({{ task.type }})
      </div>
    </div>

    <div v-if="selectedTask" class="task-properties">
      <h2>Task Properties: {{ selectedTask.name }}</h2>
      <div
        v-for="(value, key) in selectedTask"
        :key="key"
        class="property-item"
      >
        <label :for="String(key)">{{ key }}:</label>
        <input
          v-if="typeof value === 'string' || typeof value === 'number'"
          :id="String(key)"
          v-model="selectedTask[key]"
        />
        <textarea
          v-else-if="typeof value === 'object' && value !== null"
          :id="String(key)"
          v-model="selectedTask[key]"
          @input="
            updateObjectProperty(
              String(key),
              ($event.target as HTMLTextAreaElement).value
            )
          "
        ></textarea>
        <span v-else>{{ value }}</span>
      </div>
      <button @click="saveWorkflow">Save Workflow</button>
    </div>
  </div>
</template>

<script lang="ts">
import { defineComponent, ref } from "vue";

interface Task {
  id: string;
  name: string;
  type: "INLINE" | "HTTP" | "SIMPLE";
  // Add other properties as needed
  [key: string]: any;
}

export default defineComponent({
  name: "WorkflowEditor",
  setup() {
    const showOptions = ref(false);
    const tasks = ref<Task[]>([]);
    const selectedTask = ref<Task | null>(null);

    const showAddTaskOptions = () => {
      showOptions.value = !showOptions.value;
    };

    const addTask = (type: "INLINE" | "HTTP" | "SIMPLE") => {
      const newTask: Task = {
        id: `task-${Date.now()}`,
        name: `${type} Task`,
        type: type,
        // Default properties for each type
        ...(type === "HTTP" && {
          http_method: "GET",
          url: "http://example.com/api",
        }),
        ...(type === "INLINE" && {
          script: "function execute() { return {}; }",
        }),
        ...(type === "SIMPLE" && {
          task_reference_name: `${type.toLowerCase()}_task_ref`,
          input_parameters: { key1: "value1" },
        }),
      };
      tasks.value.push(newTask);
      showOptions.value = false;
    };

    const selectTask = (task: Task) => {
      selectedTask.value = task;
    };

    const updateObjectProperty = (key: string, value: string) => {
      if (selectedTask.value) {
        try {
          selectedTask.value[key] = JSON.parse(value);
        } catch (e) {
          // Handle invalid JSON input, maybe show an error message
          console.error("Invalid JSON input for key:", key, e);
        }
      }
    };

    const saveWorkflow = async () => {
      // Construct the workflow definition based on the tasks
      const workflowDefinition = {
        name: "my_new_workflow", // You might want to make this dynamic
        description: "A workflow created from the editor",
        version: 1,
        tasks: tasks.value.map((task) => {
          // Map your internal task structure to Conductor's task structure
          const conductorTask: any = {
            name: task.name,
            taskReferenceName:
              task.task_reference_name ||
              task.name.toLowerCase().replace(/\s/g, "_"),
            type: task.type,
          };

          if (task.type === "HTTP") {
            conductorTask.inputParameters = {
              http_request: {
                uri: task.url,
                method: task.http_method,
                // Add other HTTP request parameters as needed
              },
            };
          } else if (task.type === "INLINE") {
            conductorTask.inputParameters = {
              scriptExpression: task.script,
            };
          } else if (task.type === "SIMPLE") {
            conductorTask.inputParameters = task.input_parameters;
          }
          // Add other common task properties if needed
          return conductorTask;
        }),
        // Add other workflow properties as needed, e.g., inputParameters, outputParameters
      };

      console.log(
        "Sending workflow definition to Conductor:",
        JSON.stringify(workflowDefinition, null, 2)
      );

      try {
        const response = await fetch("/api/metadata/workflow", {
          method: "POST",
          headers: {
            "Content-Type": "application/json",
          },
          body: JSON.stringify(workflowDefinition),
        });

        if (response.ok) {
          const result = await response.json();
          alert("Workflow saved successfully! Workflow ID: " + result);
          console.log("API Response:", result);
        } else {
          const errorText = await response.text();
          alert("Failed to save workflow: " + errorText);
          console.error("API Error:", response.status, errorText);
        }
      } catch (error) {
        alert("An error occurred while connecting to Conductor API.");
        console.error("Network or API call error:", error);
      }
    };

    return {
      showOptions,
      tasks,
      selectedTask,
      showAddTaskOptions,
      addTask,
      selectTask,
      updateObjectProperty,
      saveWorkflow,
    };
  },
});
</script>

<style scoped>
.workflow-editor {
  padding: 20px;
  font-family: Arial, sans-serif;
}

.add-task-options {
  margin-top: 10px;
  border: 1px solid #ccc;
  padding: 10px;
  display: inline-block;
}

.add-task-options button {
  margin-right: 10px;
}

.workflow-diagram {
  border: 1px dashed #eee;
  min-height: 300px;
  margin-top: 20px;
  padding: 10px;
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.task-block {
  border: 1px solid #007bff;
  padding: 10px;
  background-color: #e7f3ff;
  cursor: pointer;
}

.task-block.selected {
  border: 2px solid #0056b3;
  background-color: #cce5ff;
}

.task-properties {
  margin-top: 20px;
  border: 1px solid #ccc;
  padding: 15px;
  background-color: #f9f9f9;
}

.property-item {
  margin-bottom: 10px;
}

.property-item label {
  display: block;
  margin-bottom: 5px;
  font-weight: bold;
}

.property-item input[type="text"],
.property-item textarea {
  width: 98%;
  padding: 8px;
  border: 1px solid #ddd;
  border-radius: 4px;
}

.property-item textarea {
  min-height: 80px;
  resize: vertical;
}
</style>
