<script setup lang="ts">
import { useRouter } from "vue-router";
import {
  Card,
  CardHeader,
  CardTitle,
  CardDescription,
  CardContent,
} from "@/components/ui/card";
import { Button } from "@/components/ui/button";

const router = useRouter();
</script>

<template>
  <div class="min-h-screen flex flex-col bg-slate-50">
    <main class="flex-1 flex justify-center items-center py-12 px-4 sm:px-6 lg:px-8">
      <Card class="w-full max-w-md bg-white rounded-3xl shadow-sm border-stroke">
        <CardHeader class="text-center pb-6">
          <img src="/assets/caselify-logo-dark.svg" alt="Caselify" class="h-8 mx-auto mb-6" />
          <CardTitle class="text-2xl font-semibold text-gray-900 mb-2">
            Check your email to activate your account
          </CardTitle>
          <CardDescription class="text-gray-600">
            Be sure to check your junk or spam folder.
          </CardDescription>
        </CardHeader>

        <CardContent class="space-y-4">
          <div class="flex justify-center mb-6">
            <div class="w-32 h-32 bg-gray-100 rounded-full flex items-center justify-center">
              <svg class="w-16 h-16 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
              </svg>
            </div>
          </div>

          <p class="text-sm text-gray-600 text-center">
            We've sent account setup instructions to your email address. Click the link in the email to complete your account setup.
          </p>

          <div class="text-center !mt-10">
            <Button
              variant="link"
              class="hover:text-primary"
              @click="router.push('/')"
            >
              Back to Home
            </Button>
          </div>
        </CardContent>
      </Card>
    </main>

    <footer class="py-8 text-center text-sm text-gray-500">
      <p>&copy;{{ new Date().getFullYear() }} Caselify. Product of Hyperlandhq</p>
    </footer>
  </div>
</template>
