<template>
  <div class="main-container">
    <TheHeaderTwo />

    <OffCanvasMobileMenu />

    <Breadcrumb :items="items" title="Individueller Sanierungsfahrplan" />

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
              <h1 class="project-details-title">Sanierungsfahr - was?!</h1>
              <p>
                Der individuelle Sanierungsfahrplan dient als Beleg für die
                erbrachte Beratung bezüglich Ihres Gebäudes. Nach einem
                Beratungsgespräch und der Datenaufnahme vor Ort werden gemeinsam
                die erforderlichen Maßnahmen zum Effizienzhaus festgelegt. Diese
                Maßnahmen können die nächsten fünfzehn Jahre durchgeführt werden
                <strong>sind aber nicht verpflichtend</strong>. Der große
                Vorteil eines individuellen Sanierungsfahrplans sind die
                zusätzlichen 5% Förderungen auf alle Maßnahmen, die im Bericht
                vorhanden sind. Zudem kann ein individueller Sanierungsfahrplan
                dazu dienen, die 5% des EEWärmeG nach Einbau einer neuen Heizung
                zu erfüllen.
              </p>

              <div class="info-boxed">
                <ul>
                  <li><span>Förderung</span>5%</li>
                  <li>
                    <span>Was wird gefördert?</span>Alle im Plan enthaltenen
                    Maßnahmen
                  </li>
                </ul>
              </div>

              <h2 class="project-details-title section-padding-top">
                Beispiel
              </h2>

              <p>
                Sie bauen eine neue Heizung ein und bekommen 50% Förderung, da
                Sie von einer alten Ölheizung auf einen Pelletofen wechseln. Ist
                diese Maßnahme <strong>zusätzlich</strong> im individuellen
                Sanierungsfahrplan enthalten, bekommen sie
                <strong>55%</strong> Zuschuss.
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
                “ Ein Sanierungsfahrplan lohnt sich bei jeder Sanierung! Sie
                sparen bares Geld. ”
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
          text: "Sanierungsfahrplan",
          active: true,
        },
      ],
    };
  },
};
</script>
