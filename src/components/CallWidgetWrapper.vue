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
