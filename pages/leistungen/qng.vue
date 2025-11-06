<template>
  <div class="main-container">
    <TheHeaderTwo />

    <OffCanvasMobileMenu />

    <Breadcrumb :items="items" title="QNG" />

    <!-- Project Details Section -->
    <div class="section-padding-top">
      <div class="container">
        <div class="row">
          <div class="col-lg-8 offset-lg-2 col-md-12">
            <!-- Project Details Content Start -->
            <div
              class="project-details-content"
              data-aos="fade-up"
              data-aos-delay="300"
            >
              <h1 class="project-details-title">Was ist das?</h1>
              <p>
                Das QNG-Zertifikat für Gebäude und Bauprojekte soll
                sicherstellen, dass diese bestimmte Nachhaltigkeitsstandards
                erfüllen. Dazu gehören beispielsweise die Verwendung
                umweltfreundlicher Baustoffe, eine hohe Energieeffizienz und
                eine optimierte Ressourcennutzung.

                <br />
                Die DGNB prüft und bewertet dabei verschiedene Aspekte des
                Gebäudes oder Bauprojekts, darunter die Planung und Konzeption,
                die Umsetzung, den Betrieb und die Instandhaltung. Dabei fließen
                auch ökologische, ökonomische und soziale Aspekte in die
                Bewertung mit ein.

                <br />
                Das QNG-Zertifikat für nachhaltiges Bauen ist somit ein
                wichtiger Indikator für eine umweltbewusste und nachhaltige
                Bauweise.
              </p>
            </div>
            <!-- Project Details Content End -->
          </div>
        </div>
      </div>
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

  data() {
    return {
      items: [
        {
          text: "Startseite",
          to: "/",
        },
        {
          text: "Leistungen",
          to: "/leistungen",
        },
        {
          text: "QNG",
          active: true,
        },
      ],
    };
  },
};
</script>
