
<script setup lang="ts">
import p5 from 'p5';
import { useP5 } from '../composables/useP5';
import { onMounted, ref } from 'vue';


const { continens } = useP5((p: p5) => {

//con este vaivén finaliza el curso de Apps y Arte Multimedia Hasta Pronto

  const posicion = ref<number>(6)

  const palabras: string[] = ['Con', 'este', 'vaivén', 'finaliza', 'el', 'curso', 'de', 'Apps', 'y', 'Arte', 'Multimedia']

  const hastapronto: string[] = ['Hasta Pronto']

  let orden = 0
  let posicionX: number
  let reboteX = 25
  let noLoop = false

  let rotation = 0
  let angulo = 0
  let velocidad = 5

  p.setup = () => {
    posicionX = 400
    p.createCanvas(800, 600)
    p.background(130)

    //posicionX += posicion.value

    if (posicionX > 800) posicionX = -10

    p.frameRate(25)

  }

  p.draw = () => {

      p.background(130)
      p.fill(255)
      p.textSize(80)

      posicionX += reboteX

      let palabra = palabras[orden % palabras.length]
      let ancho = p.textWidth(palabra)

      if (posicionX + ancho >= p.width) {
        posicionX = p.width - ancho
        reboteX = -Math.abs(reboteX)
        orden++

        if(orden >= palabras.length) noLoop = true

      } else if (posicionX <= 0) {
        posicionX = 0
        reboteX = Math.abs(reboteX)
        orden++

        if (orden >= palabras.length) noLoop = true
      }

      palabra = palabras[orden % palabras.length]
      ancho = p.textWidth(palabra)

      posicionX = Math.max(0, Math.min(posicionX, p.width - ancho))

      p.text(palabra, posicionX, 300)

      if (noLoop) {

        p.background(130)
        p.fill(255)
        p.textSize(80)
        p.textAlign(p.CENTER, p.CENTER)
        
        p.push()
        p.translate(p.width / 2, p.height / 2)
        p.rotate(p.radians(rotation))
        //p.noLoop()
        p.text('Hasta Pronto', 0, 0)

        p.pop()
        
        rotation += 2
        rotation += velocidad

        return
      }

}

p.mousePressed = () => {

  if (noLoop) {
    noLoop = false 
    orden = 0
    posicionX = p.width / 2
    reboteX = 25
    rotation = 0
    return
  }

  reboteX *= -1
  orden = (orden + 1) % palabras.length
     }

});

onMounted(() => {
  if (continens.value) {
    continens.value.style.boxShadow = '2px 2px 10px rgba(0, 0, 0, 0.15)'
  }

})

</script>

<template>
  <div class="flex justify-center mt-6">
    <div class="w-fit" ref="continens"></div>
  </div>

</template>


<style scoped>

</style>