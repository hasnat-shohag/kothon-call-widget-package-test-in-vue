# Integrating Kothon Call Widget with Vue 3 + TypeScript + Vite

This guide provides step-by-step instructions on how to integrate the `kothon-call-widget` (a React component) into a Vue 3 application built with Vite.

## Prerequisites

- A working Vue 3 + TypeScript + Vite project.
- Node.js and npm (or yarn) installed.

## Step 1: Install Dependencies

The `kothon-call-widget` is a React component, so you need to install `react` and `react-dom` as dependencies in your Vue project.

```bash
npm install kothon-call-widget react react-dom
```

You will also need the types for React:

```bash
npm install @types/react @types/react-dom --save-dev
```

## Step 2: Configure Environment Variables

Create a `.env` file in the root of your project to store your credentials securely.

```
VITE_WEBRTC_CONNECTION_URL=YOUR_WEBRTC_CONNECTION_URL
VITE_AGENT_ID=YOUR_AGENT_ID
```

Replace `YOUR_WEBRTC_CONNECTION_URL` and `YOUR_AGENT_ID` with the actual credentials provided by Kothon.

**Note:** Vite automatically loads environment variables prefixed with `VITE_` from the `.env` file.

## Step 3: Create a Vue Wrapper for the React Component

Since you are using a React component in a Vue application, it's best practice to create a wrapper component to handle the rendering and lifecycle of the React component.

Create a new file `src/components/CallWidgetWrapper.vue`:

```vue
<template>
	<div ref="reactRoot"></div>
</template>

<script setup lang="ts">
import { onMounted, onUnmounted, ref, watch, toRefs } from "vue";
import React from "react";
import { createRoot, Root } from "react-dom/client";
import KothonCallWidget from "kothon-call-widget";
import "kothon-call-widget/styles.css";

// Define props
const props = defineProps({
	setShowCallWidget: {
		type: Function,
		required: true,
	},
	connectionUrl: {
		type: String,
		required: true,
	},
	pipelineConfig: {
		type: Object,
		required: true,
	},
	setErrorList: {
		type: Function,
		required: true,
	},
});

const { setShowCallWidget, connectionUrl, pipelineConfig, setErrorList } =
	toRefs(props);

const reactRoot = ref<HTMLDivElement | null>(null);
let root: Root | null = null;

const renderReactComponent = () => {
	if (reactRoot.value) {
		const reactElement = React.createElement(KothonCallWidget, {
			setShowCallWidget: setShowCallWidget.value,
			connectionUrl: connectionUrl.value,
			pipelineConfig: pipelineConfig.value,
			setErrorList: setErrorList.value,
		});

		if (!root) {
			root = createRoot(reactRoot.value);
		}

		root.render(reactElement);
	}
};

onMounted(() => {
	renderReactComponent();
});

onUnmounted(() => {
	root?.unmount();
});

// Watch for prop changes and re-render
watch([setShowCallWidget, connectionUrl, pipelineConfig, setErrorList], () => {
	renderReactComponent();
});
</script>
```

## Step 4: Use the Wrapper in Your Application

Now you can use the `CallWidgetWrapper` component in your main `App.vue` file or any other component.

Here is an example of how to use it in `src/App.vue`:

```vue
<template>
	<div>
		<button @click="toggleCallWidget">Call Agent</button>
		<CallWidgetWrapper
			v-if="showCallWidget"
			:setShowCallWidget="setShowCallWidget"
			:connectionUrl="connectionUrl"
			:pipelineConfig="pipelineConfig"
			:setErrorList="setErrorList"
		/>
	</div>
</template>

<script setup lang="ts">
import { ref } from "vue";
import CallWidgetWrapper from "./components/CallWidgetWrapper.vue";

const showCallWidget = ref(false);
const errorList = ref([]);

// Load credentials from environment variables
const connectionUrl = import.meta.env.VITE_WEBRTC_CONNECTION_URL;
const pipelineConfig = { agent_id: import.meta.env.VITE_AGENT_ID };

const toggleCallWidget = () => {
	showCallWidget.value = !showCallWidget.value;
};

const setShowCallWidget = (value: boolean) => {
	showCallWidget.value = value;
};

const setErrorList = (errors: any) => {
	errorList.value = errors;
};
</script>
```

## Step 5: Run the Application

You can now run your Vite development server to see the `kothon-call-widget` in action.

```bash
npm run dev
```
