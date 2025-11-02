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

// Replace with your actual credentials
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
