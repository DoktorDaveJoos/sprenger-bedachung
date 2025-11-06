<template>
  <div class="main-container">
    <TheHeaderTwo />

    <OffCanvasMobileMenu />

    <Breadcrumb :items="items" title="Baubegleitung" />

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
              <h1 class="project-details-title">Team.</h1>
              <p>
                Es besteht weiterhin die Pflicht der Einbindung eines
                Sachverständiger. Die Kosten für Fachplanung und Baubegleitung
                werden bezuschusst. Der Zuschuss für den Eigentümer liegt bei
                50% bei einer maximalen Summe von 10.000€ im Jahr.
              </p>
            </div>
            <!-- Project Details Content End -->
          </div>
        </div>

        <!-- Blockqute area Start -->
        <div class="row section-padding">
          <div
            class="col-lg-8 offset-lg-2 col-md-12"
            data-aos="fade-up"
            data-aos-delay="300"
          >
            <blockquote class="blockquote">
              <p>
                “ Gerne berate und begleite ich Sie über die gesamte Bauphase! ”
              </p>
              <footer class="blockquote-footer">
                <h2 class="title-name">Hannes Jungert</h2>
                <h4 class="title-desig">Energieberater</h4>
              </footer>
            </blockquote>
          </div>
        </div>
        <!-- Blockqute area End -->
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
          text: "Baubegleitung",
          active: true,
        },
      ],
    };
  },
};
</script>
