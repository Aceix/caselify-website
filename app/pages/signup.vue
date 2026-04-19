<script setup lang="ts">
import { ref } from "vue";
import { useRouter } from "vue-router";
import { useForm } from "vee-validate";
import { toTypedSchema } from "@vee-validate/zod";
import * as z from "zod";
// Assuming shadcn-vue components are installed in components/ui
import {
  Card,
  CardHeader,
  CardTitle,
  CardDescription,
  CardContent,
} from "@/components/ui/card";
import {
  FormField,
  FormItem,
  FormLabel,
  FormControl,
  FormMessage,
} from "@/components/ui/form";
import { Input } from "@/components/ui/input";
import { Button } from "@/components/ui/button";
import { Checkbox } from "@/components/ui/checkbox";
import { toast } from "vue-sonner";

// Replace with your UI Select components or use a native select
import {
  Select,
  SelectContent,
  SelectItem,
  SelectTrigger,
  SelectValue,
} from "@/components/ui/select";

const router = useRouter();
const config = useRuntimeConfig();

// Define validation schema
const signupSchema = toTypedSchema(
  z.object({
    firstName: z.string().min(1, "First name is required"),
    lastName: z.string().min(1, "Last name is required"),
    firmName: z.string().min(1, "Name of firm is required"),
    numOfEmployees: z.string().optional(),
    adminEmail: z.string().email("Invalid email address"),
    adminPhoneNumber: z.string().min(1, "Phone number is required"),
    countryId: z.string().min(1, "Country is required"),
    receiveNewsletters: z.boolean().default(false),
  })
);

const { handleSubmit, isSubmitting } = useForm({
  validationSchema: signupSchema,
  initialValues: {
    receiveNewsletters: true,
  },
});

// Basic list of countries for the select (can be replaced with API fetch)
const countries = [
  { id: "NG", title: "Nigeria" },
  { id: "US", title: "United States" },
  { id: "GB", title: "United Kingdom" },
  { id: "CA", title: "Canada" },
  { id: "ZA", title: "South Africa" },
];

const onSubmit = handleSubmit(async (values: any) => {
  try {
    const apiBaseUrl = config.public.apiBaseUrl || "https://api.caselify.com";
    
    // Call the Go backend endpoint
    const response = await $fetch(`${apiBaseUrl}/auth/sign-up`, {
      method: "POST",
      body: {
        firstName: values.firstName,
        lastName: values.lastName,
        firmName: values.firmName,
        numOfEmployees: values.numOfEmployees || "1",
        adminEmail: values.adminEmail,
        adminPhoneNumber: values.adminPhoneNumber,
        countryId: values.countryId,
        receiveNewsletters: values.receiveNewsletters,
      },
    });

    toast.success("Signed up successfully", {
      description: "Please check your email for account setup instructions",
    });

    // Optionally redirect to a success page
    // router.push({ name: "activate-account" });
    
    // For now, clear the form or show success state
  } catch (error: any) {
    const errorMessage = error.data?.message || error.message || "Failed to sign up";
    toast.error("Signup failed", {
      description: errorMessage,
    });
  }
});
</script>

<template>
  <div class="min-h-screen flex flex-col bg-slate-50">
    <main class="flex-1 flex justify-center items-center py-12 px-4 sm:px-6 lg:px-8">
      <Card class="w-full max-w-lg bg-white rounded-3xl shadow-sm border-stroke">
        <CardHeader class="text-center pb-6">
          <img src="/assets/caselify-logo-dark.svg" alt="Caselify" class="h-8 mx-auto mb-6" />
          <CardTitle class="text-2xl font-semibold text-gray-900 mb-2">
            Welcome to Caselify
          </CardTitle>
          <CardDescription class="text-gray-600">
            Get started - 14 day free trial. No credit card needed.
          </CardDescription>
        </CardHeader>

        <CardContent>
          <form @submit="onSubmit" class="space-y-4">
            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
              <FormField v-slot="{ componentField }" name="firstName">
                <FormItem>
                  <FormLabel>First name</FormLabel>
                  <FormControl>
                    <Input placeholder="Enter your first name" v-bind="componentField" />
                  </FormControl>
                  <FormMessage />
                </FormItem>
              </FormField>

              <FormField v-slot="{ componentField }" name="lastName">
                <FormItem>
                  <FormLabel>Last name</FormLabel>
                  <FormControl>
                    <Input placeholder="Enter your last name" v-bind="componentField" />
                  </FormControl>
                  <FormMessage />
                </FormItem>
              </FormField>
            </div>

            <FormField v-slot="{ componentField }" name="firmName">
              <FormItem>
                <FormLabel>Name of firm</FormLabel>
                <FormControl>
                  <Input placeholder="Enter the name of your firm" v-bind="componentField" />
                </FormControl>
                <FormMessage />
              </FormItem>
            </FormField>

            <FormField v-slot="{ componentField }" name="numOfEmployees">
              <FormItem>
                <FormLabel>Number of Employees</FormLabel>
                <FormControl>
                  <Select v-bind="componentField">
                    <SelectTrigger>
                      <SelectValue placeholder="Select number of employees" />
                    </SelectTrigger>
                    <SelectContent>
                      <SelectItem value="1-5">1 - 5</SelectItem>
                      <SelectItem value="6-20">6 - 20</SelectItem>
                      <SelectItem value="21-50">21 - 50</SelectItem>
                      <SelectItem value="50+">50+</SelectItem>
                    </SelectContent>
                  </Select>
                </FormControl>
                <FormMessage />
              </FormItem>
            </FormField>

            <FormField v-slot="{ componentField }" name="adminEmail">
              <FormItem>
                <FormLabel>Email Address</FormLabel>
                <FormControl>
                  <Input type="email" placeholder="Enter your email" v-bind="componentField" />
                </FormControl>
                <FormMessage />
              </FormItem>
            </FormField>

            <FormField v-slot="{ componentField }" name="adminPhoneNumber">
              <FormItem>
                <FormLabel>Phone Number</FormLabel>
                <FormControl>
                  <Input type="tel" placeholder="Enter your phone number" v-bind="componentField" />
                </FormControl>
                <FormMessage />
              </FormItem>
            </FormField>

            <FormField v-slot="{ componentField }" name="countryId">
              <FormItem>
                <FormLabel>Country</FormLabel>
                <FormControl>
                  <Select v-bind="componentField">
                    <SelectTrigger>
                      <SelectValue placeholder="Select a country" />
                    </SelectTrigger>
                    <SelectContent>
                      <SelectItem v-for="country in countries" :key="country.id" :value="country.id">
                        {{ country.title }}
                      </SelectItem>
                    </SelectContent>
                  </Select>
                </FormControl>
                <FormMessage />
              </FormItem>
            </FormField>

            <FormField v-slot="{ value, handleChange }" name="receiveNewsletters">
              <FormItem class="flex flex-row items-start space-x-3 space-y-0 rounded-md border p-4 shadow-sm mt-6">
                <FormControl>
                  <Checkbox :checked="value" @update:checked="handleChange" />
                </FormControl>
                <div class="space-y-1 leading-none">
                  <FormLabel>
                    Yes, send me news and updates from Caselify
                  </FormLabel>
                </div>
              </FormItem>
            </FormField>

            <Button
              type="submit"
              class="w-full bg-black text-white hover:bg-gray-800 mt-6"
              :disabled="isSubmitting"
            >
              <span v-if="isSubmitting" class="mr-2 h-4 w-4 animate-spin rounded-full border-2 border-white border-t-transparent"></span>
              Get Started
            </Button>
          </form>
        </CardContent>
      </Card>
    </main>

    <footer class="py-8 text-center text-sm text-gray-500">
      <p>&copy;{{ new Date().getFullYear() }} Caselify. Product of Hyperlandhq</p>
    </footer>
  </div>
</template>
