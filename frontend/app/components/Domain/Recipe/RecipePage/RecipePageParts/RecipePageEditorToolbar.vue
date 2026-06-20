<template>
  <div class="d-flex justify-start align-top flex-wrap">
    <RecipeImageUploadBtn
      class="my-2"
      :slug="recipe.slug"
      @upload="uploadImage"
      @refresh="imageKey++"
      @delete="deleteImage"
    />
    <v-btn
      class="my-2 ml-1"
      color="accent"
      :loading="generatingImage"
      :disabled="!recipe.slug || !group?.aiProviderSettings?.imageGenerationProviderEnabled"
      @click="generateImage"
    >
      <v-icon start>
        {{ $globals.icons.robot }}
      </v-icon>
      {{ $t("recipe.generate-image") }}
    </v-btn>
    <RecipeSettingsMenu
      v-model="recipe.settings"
      class="my-2 mx-1"
      :is-owner="recipe.userId == user.id"
      @upload="uploadImage"
    />
    <v-spacer />
    <v-select
      v-model="recipe.userId"
      class="my-2"
      max-width="300"
      :items="allUsers"
      :item-props="itemsProps"
      :label="$t('general.owner')"
      :disabled="!canEditOwner"
      variant="outlined"
      density="compact"
    >
      <template #prepend>
        <UserAvatar
          :user-id="recipe.userId"
          :tooltip="false"
        />
      </template>
    </v-select>
  </div>
</template>

<script setup lang="ts">
import { computed } from "vue";
import { usePageState, usePageUser } from "~/composables/recipe-page/shared-state";
import type { NoUndefinedField } from "~/lib/api/types/non-generated";
import type { Recipe } from "~/lib/api/types/recipe";
import { useUserApi } from "~/composables/api";
import RecipeImageUploadBtn from "~/components/Domain/Recipe/RecipeImageUploadBtn.vue";
import RecipeSettingsMenu from "~/components/Domain/Recipe/RecipeSettingsMenu.vue";
import { useUserStore } from "~/composables/store/use-user-store";
import UserAvatar from "~/components/Domain/User/UserAvatar.vue";
import { useHouseholdStore } from "~/composables/store";
import { useGroupSelf } from "~/composables/use-groups";
import { alert } from "~/composables/use-toast";

const recipe = defineModel<NoUndefinedField<Recipe>>({ required: true });

const { user } = usePageUser();
const api = useUserApi();
const i18n = useI18n();
const { imageKey } = usePageState(recipe.value.slug);
const { group } = useGroupSelf();
const generatingImage = ref(false);

const canEditOwner = computed(() => {
  return user.id === recipe.value.userId || user.admin;
});

const { store: allUsers } = useUserStore();
const { store: households } = useHouseholdStore();

function itemsProps(item: any) {
  const owner = allUsers.value.find(u => u.id === item.id);
  return {
    value: item.id,
    title: item.fullName,
    subtitle: owner ? households.value.find(h => h.id === owner.householdId)?.name || "" : "",
  };
}

async function uploadImage(fileObject: File) {
  if (!recipe.value || !recipe.value.slug) {
    return;
  }
  const newVersion = await api.recipes.updateImage(recipe.value.slug, fileObject);
  if (newVersion?.data?.image) {
    recipe.value.image = newVersion.data.image;
  }
  imageKey.value++;
}

async function deleteImage() {
  // The image is already deleted on the backend, just need to update the UI
  recipe.value.image = "";
  imageKey.value++;
}

async function generateImage() {
  if (!recipe.value || !recipe.value.slug) {
    return;
  }

  generatingImage.value = true;
  const { data, error } = await api.recipes.generateImage(recipe.value.slug, recipe.value);
  generatingImage.value = false;

  if (data?.image) {
    recipe.value.image = data.image;
    imageKey.value++;
    alert.success(i18n.t("recipe.recipe-image-updated"));
  }
  else {
    alert.error(getGenerateImageError(error));
  }
}

function getGenerateImageError(error: unknown) {
  const fallback = i18n.t("recipe.generate-image-failed");
  if (!error || typeof error !== "object" || !("response" in error)) {
    return fallback;
  }

  const response = (error as { response?: { data?: { detail?: string | { message?: string } } } }).response;
  const detail = response?.data?.detail;
  if (typeof detail === "string") {
    return detail;
  }

  return detail?.message || fallback;
}
</script>
