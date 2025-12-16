<template>
	<h1>Hi {{ username }}</h1>
</template>

<script setup>
	import { ref, onMounted } from "vue";

	const username = ref("");

	const fetchUsername = async () => {
		try {
			const response = await fetch(
				"http://localhost:5000/api/new-route",
				{
					method: "GET",
					headers: {
						"Content-Type": "application/json",
					},
				}
			);
			if (!response.ok) {
				throw new Error("Failed to fetch name");
			}
			const data = await response.json();
			username.value = data.username;
		} catch (error) {
			console.error("Error fetching name", error);
		}
	};

	onMounted(async () => {
		fetchUsername();
	});
</script>
