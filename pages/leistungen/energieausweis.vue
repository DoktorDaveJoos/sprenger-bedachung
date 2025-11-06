<template>
  <div class="main-container">
    <TheHeaderTwo />

    <OffCanvasMobileMenu />

    <Breadcrumb :items="items" title="Energieausweis" />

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
                Für einen Verkauf, Neubau oder eine Vermietung ist ein
                Energieausweis verpflichtend. Daher gibt es verschiedene Arten
                von Energieausweisen. Zum einen den Verbrauchsausweis der wie
                der Name schon sagt, anhand vom Verbrauch gemessen bzw. erstellt
                wird. Hierfür wird berechnet wie viel Energie für Heizung und
                Warmwasser in den vergangenen drei Jahren verbraucht wurde. Was
                bei z.B. neuen Mietern wieder anders sein kann je nach dem, wie
                sparsam die Personen davor waren.
                <br />
                <br />
                Für Neubauten aber auch für Bestandsgebäude kann auch ein
                Bedarfsausweis erstellt werden. Hierfür wird eine
                Energiebedarfsrechnung durchgeführt mit genauen Eckdaten des
                Gebäudes (Wandaufbau, Fenster, Haustüre, Dachaufbau,
                Wärmebrücken, etc.). Häuser, welche unter Denkmalschutz stehen
                benötigen allerdings keinen Energieausweis.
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
          text: "Energieausweis",
          active: true,
        },
      ],
    };
  },
};
</script>
