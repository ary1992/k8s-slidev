<template>
  <div class="canvas agenda">
    <div class="agenda__bar" />
    <div class="agenda__inner">
      <div class="eyebrow">Today's Session</div>
      <div class="agenda__title">Agenda</div>
      <div class="agenda__list">
        <slot />
      </div>
    </div>
  </div>
</template>
