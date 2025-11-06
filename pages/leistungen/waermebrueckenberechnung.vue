<template>
  <div class="main-container">
    <TheHeaderTwo />

    <OffCanvasMobileMenu />

    <Breadcrumb :items="items" title="Wärmebrückenberechnung" />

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
              <h1 class="project-details-title">Weniger ist Mehr!</h1>
              <p>
                Warum mehr isolieren als notwendig, wenn sich durch eine
                richtige Berechnung der Wärmebrücken, unnötiger Aufwand an der
                Sanierung einsparen lässt. Wärmebrücken oder auch Kältebrücken
                genannt verstärken den Zugluft- Effekt und sind Nährboden für
                Schimmel und Feuchtigkeit. Über sie gelangt warme Luft schneller
                nach draußen und daher kühlt ein Gebäude schneller ab bzw.
                verbraucht mehr Energie. Wärmebrücken sind bedingt anhand der
                geometrischen Form z.B. eine Außenecke oder durch
                unterschiedliche Stoffe, die aufeinandertreffen. Um den
                Wärmestrom nachhaltig zu reduzieren und somit Heizenergie,
                Schimmelpilzbildung und Tauwassereinfall zu eliminieren ist eine
                genaue Berechnung und Detailplanung notwendig.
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
          text: "Wärmebrückenberechnung",
          active: true,
        },
      ],
    };
  },
};
</script>
