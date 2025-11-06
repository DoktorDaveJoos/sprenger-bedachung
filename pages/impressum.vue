<template>
  <div class="main-container">
    <TheHeaderTwo />

    <OffCanvasMobileMenu />

    <div class="flex flex-col items-center space-y-8 p-8">
      <h1>Impressum</h1>

      <h2>Angaben gem&auml;&szlig; &sect; 5 TMG</h2>
      <p>
        Hannes Jungert<br />
        (Einzelunternehmer)<br />
        Rebhuhnweg 16<br />
        88213 Ravensburg
      </p>

      <h2>Kontakt</h2>
      <p>
        Telefon: +49 (0) 152 230 213 07<br />
        E-Mail: hannes.jungert@energieberatung-rv.de
      </p>

      <h2>Gewerbeanmeldung</h2>
      <p>
        Die Gewerbeanmeldung nach &sect; 34c GewO wurde am 01.06.2021 durch
        Ordnungsamt Musterstadt erteilt.
      </p>

      <h2>
        Verbraucher&shy;streit&shy;beilegung/Universal&shy;schlichtungs&shy;stelle
      </h2>
      <p>
        Wir sind nicht bereit oder verpflichtet, an Streitbeilegungsverfahren
        vor einer Verbraucherschlichtungsstelle teilzunehmen.
      </p>
    </div>

    <Footer />

    <client-only>
      <back-to-top class="scroll-top" bottom="30px">
        <i class="arrow-top icofont-rounded-up"></i>
        <i class="arrow-bottom icofont-rounded-up"></i>
      </back-to-top>
    </client-only>
  </div>
</template>

<script>
export default {
  components: {
    TheHeaderTwo: () => import("@/components/TheHeaderTwo"),
    OffCanvasMobileMenu: () => import("@/components/OffCanvasMobileMenu"),
    Footer: () => import("@/components/Footer"),
  },

  head() {
    return {
      title: "Datenschutz",
    };
  },
};
</script>
