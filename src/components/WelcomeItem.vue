<template>
  <div class="welcome-item" style="display: flex; gap: 14px; padding: 16px; background: white; border-radius: 12px; margin-bottom: 16px;">
    <div class="icon" style="width: 42px; height: 42px; display: grid; place-items: center; background: #f3f7fb; border-radius: 12px;">
      <slot name="icon" />
    </div>
    <div>
      <h2 style="margin: 0 0 8px; font-size: 1rem;"> <slot name="heading" /></h2>
      <div><slot /></div>
    </div>
  </div>
</template>
