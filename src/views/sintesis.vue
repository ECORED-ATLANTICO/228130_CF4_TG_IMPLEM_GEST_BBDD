<template lang="pug">
.curso-main-container.pb-3
  BannerInterno(icono="fas fa-sitemap" titulo="Síntesis")
  .container.tarjeta.tarjeta--blanca.p-4.p-md-5

    p.mb-5 El siguiente mapa integra los criterios y especificidades de los conocimientos expuestos en el presente componente formativo:

    .row.justify-content-center
      .col-lg-10.mb-5
        figure
          img(src="@/assets/curso/temas/sintesis.svg", alt="En el componente de documentación y diagnóstico de servicios, se define las transacciones y alimentación de las bases de datos, con información o datos. 1. Salvaguarda y recuperación de información: implica evaluar  concurrencia, describir fallos, control y acceso a información. Se debe contar con elementos de recuperación. 2. Soportes de salvaguarda: implican ventajas y desventajas en relación con la información y datos. La salvaguarda se hace con diferentes tipos de recuperación y procurando la integridad (copias de seguridad). 3. Documentación y control de acceso: se contemplan conceptos y acciones como: integridad, seguridad, registros, sistemas gestores, control de acceso obligatorio y control de acceso discrecional.")
      .col-auto
        a.anexo.mb-4(:href="obtenerLink('/downloads/Sintesis.pdf')" target="_blank")
          .anexo__icono
            img(src="@/assets/template/icono-pdf.svg")
          .anexo__texto
            p Anexo. Síntesis

</template>

<script>
export default {
  name: 'Sintesis',
  data: () => ({
    // variables de vue
  }),
  mounted() {
    this.$nextTick(() => {
      this.$aosRefresh()
    })
  },
  updated() {
    this.$aosRefresh()
  },
}
</script>

<style lang="sass"></style>
