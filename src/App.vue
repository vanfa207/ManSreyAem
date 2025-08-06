<template>
  <div class="min-h-screen flex items-center justify-center bg-gradient-to-br from-purple-200 to-pink-200 p-4 font-sans">
    <div class="bg-white p-8 rounded-3xl shadow-2xl w-full max-w-md transform transition-all duration-500 ease-in-out">
      <!-- Form 1: Login -->
      <div v-if="currentForm === 1">
        <h2 class="text-3xl font-bold text-center text-purple-700 mb-8">បញ្ជូលលេខសម្ងាត់</h2> <!-- Enter Password -->
        <form @submit.prevent="handleLogin">
          <div class="mb-6">
            <label for="password" class="sr-only">លេខសម្ងាត់</label> <!-- Password -->
            <input
              type="password"
              id="password"
              class="shadow-inner appearance-none border-2 border-purple-300 rounded-lg w-full py-3 px-4 text-gray-700 leading-tight focus:outline-none focus:ring-4 focus:ring-purple-400 focus:border-purple-500 transition duration-300 ease-in-out text-center text-lg"
              placeholder="លេខសម្ងាត់" 
              v-model="password"
              required
            />
          </div>
          <p v-if="errorMessage" class="text-red-500 text-sm mb-4 text-center">{{ errorMessage }}</p>
          <button
            type="submit"
            class="w-full bg-gradient-to-r from-purple-500 to-pink-500 hover:from-purple-600 hover:to-pink-600 text-white font-bold py-3 px-4 rounded-lg focus:outline-none focus:shadow-outline transition duration-300 ease-in-out transform hover:scale-105 shadow-lg"
          >
            បន្ត <!-- Continue -->
          </button>
        </form>
      </div>

      <!-- Form 2: Hey YuE Card -->
      <div v-else-if="currentForm === 2" class="text-center">
        <h2 class="text-4xl font-extrabold text-purple-800 mb-4 animate-fade-in">Man sreyAem❤️</h2>
        <p class="text-gray-600 text-lg mb-2 animate-fade-in delay-100">
          ថ្ងៃនេះ: {{ currentDisplayDateTime }}
        </p> <!-- Current Date and Time -->
        <p class="text-gray-600 text-lg mb-6 animate-fade-in delay-100">
          ចាប់ពីថ្ងៃស្រលាញ់គ្នា 31/07/2025 បាន {{ daysSinceLoveDate }} ថ្ងៃ
        </p> <!-- Days since 20/12/2021 -->
        <div class="mb-8 flex justify-center animate-fade-in delay-200">
          <img
            src="/src/assets/mylove.jpg"
            alt="Illustration of two people"
            class="rounded-lg shadow-md max-w-full h-auto border-4 border-purple-300"
            @error="onImageError"
          />
        </div>
        <p class="text-gray-700 text-lg mb-8 leading-relaxed animate-fade-in delay-300">
          Just wanted to send a little something your way to remind you<br />how much you mean to me.
        </p>
        <button
          @click="handleFlipForSurprise"
          class="w-full bg-gradient-to-r from-purple-500 to-pink-500 hover:from-purple-600 hover:to-pink-600 text-white font-bold py-3 px-4 rounded-lg focus:outline-none focus:shadow-outline transition duration-300 ease-in-out transform hover:scale-105 shadow-lg animate-bounce-in"
        >
          Flip for a Surprise!
        </button>
        <button
          @click="handleLogout"
          class="mt-6 w-full bg-gray-300 hover:bg-gray-400 text-gray-800 font-bold py-2 px-4 rounded-lg focus:outline-none focus:shadow-outline transition duration-300 ease-in-out transform hover:scale-105"
        >
          Logout
        </button>
      </div>

      <!-- Form 3: My Princess -->
      <div v-else-if="currentForm === 3" class="text-center">
        <h2 class="text-4xl font-extrabold text-pink-700 mb-4 animate-fade-in">My Princess❤️</h2>
        <p class="text-gray-700 text-xl mb-8 leading-relaxed animate-fade-in delay-100" style="white-space: pre-wrap;">
          ជូនចំពោះព្រះនាងរបស់បង បងដឹងថាបងមិនមែនជាមនុស្សប្រុសល្អប៉ុន្មានទេតែបងសន្យាថាបងនឹងខំប្រឹងអោយអស់ពីលទ្ធភាពដើម្បីអោយអូនសប្បាយចិត្ត ពេញចិត្តបង១០០%បងស្រឡាញ់អូន Man sreyAem❤️
        </p>
        <p class="text-purple-600 text-2xl font-semibold mb-8 animate-fade-in delay-200">❤️B s l o❤️</p>
        <button
          @click="handleGoBackFromForm3"
          class="w-full bg-gray-300 hover:bg-gray-400 text-gray-800 font-bold py-3 px-4 rounded-lg focus:outline-none focus:shadow-outline transition duration-300 ease-in-out transform hover:scale-105"
        >
          Go Back
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';

// Reactive state variables
const password = ref('');
const currentForm = ref(1); // 1: Login, 2: Hey YuE, 3: My Princess
const errorMessage = ref('');
const currentDisplayDateTime = ref(''); // For displaying current date and time (fixed year 2025)
const daysSinceLoveDate = ref(0); // For displaying days since 20/12/2021

// Function to update the date and time and calculate days
const updateDateTimeAndDays = () => {
  const now = new Date();
  const day = String(now.getDate()).padStart(2, '0');
  const month = String(now.getMonth() + 1).padStart(2, '0'); // Months are 0-indexed
  const year = '2025'; // Fixed year as requested for display
  const hours = String(now.getHours()).padStart(2, '0');
  const minutes = String(now.getMinutes()).padStart(2, '0');
  const seconds = String(now.getSeconds()).padStart(2, '0');

  // Update current display date and time
  currentDisplayDateTime.value = `${day}/${month}/${year} ${hours}:${minutes}:${seconds}`;

  // Calculate days since 20/12/2021
  const loveDate = new Date('2025-07-31T00:00:00'); // Use ISO format for consistent parsing
  const timeDiff = Math.abs(now.getTime() - loveDate.getTime()); // Difference in milliseconds
  daysSinceLoveDate.value = Math.floor(timeDiff / (1000 * 60 * 60 * 24)); // Convert to days
};

// Update date and time on component mount and then every second
onMounted(() => {
  updateDateTimeAndDays(); // Initial call
  setInterval(updateDateTimeAndDays, 1000); // Update every second
});

// Function to handle login (Form 1 submission)
const handleLogin = () => {
  // Check if the password is correct
  if (password.value === '310725') {
    currentForm.value = 2; // Go to Form 2 (Hey YuE)
    errorMessage.value = ''; // Clear any previous error messages
  } else {
    errorMessage.value = 'លេខសម្ងាត់មិនត្រឹមត្រូវ. សូម​ព្យាយាម​ម្ដង​ទៀត.'; // Invalid password. Please try again.
  }
};

// Function to go to Form 3 from Form 2
const handleFlipForSurprise = () => {
  currentForm.value = 3; // Go to Form 3 (My Princess)
};

// Function to go back to Form 2 from Form 3
const handleGoBackFromForm3 = () => {
  currentForm.value = 2; // Go back to Form 2
};

// Function to logout (go back to Form 1)
const handleLogout = () => {
  currentForm.value = 1;
  password.value = ''; // Clear password on logout
  errorMessage.value = ''; // Clear any error messages
};

// Handle image loading errors
const onImageError = (event) => {
  event.target.onerror = null; // Prevent infinite loop if placeholder also fails
  event.target.src = "https://placehold.co/300x200/cccccc/333333?text=Image+Not+Found";
};
</script>

<style lang="scss" scoped>
/*
  Tailwind CSS is primarily utility-first, so most styling is done directly
  in the template using classes. This scoped style block can be used for
  any custom animations or more complex CSS if needed, but for simple
  fade-in and bounce-in, Tailwind's JIT/animations can often suffice.
*/

/* Example of custom animation if Tailwind's built-in ones aren't enough */
@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

.animate-fade-in {
  animation: fadeIn 0.5s ease-out forwards;
}

.delay-100 { animation-delay: 0.1s; }
.delay-200 { animation-delay: 0.2s; }
.delay-300 { animation-delay: 0.3s; }

/* For bounce-in, Tailwind's 'animate-bounce' might be used, or a custom one */
@keyframes bounceIn {
  0% {
    transform: scale(0.8);
    opacity: 0;
  }
  60% {
    transform: scale(1.05);
    opacity: 1;
  }
  80% {
    transform: scale(0.95);
  }
  100% {
    transform: scale(1);
  }
}

.animate-bounce-in {
  animation: bounceIn 0.8s ease-out forwards;
}
</style>
