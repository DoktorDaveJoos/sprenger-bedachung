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
              <h1 class="project-details-title">Eine Kleinigkeit.</h1>
              <p>
                Um Einzelmaßnahmen beantragen zu können muss eine technische
                Produktbeschreibung zum Objekt mit der zu durchführenden
                Maßnahme erstellt werden. Anschließend kann der Eigentümer eine
                Einzelmaßnahme z.B. Tausch der Fenster beantragen (Bafa oder KFW
                beides möglich). Abschließend wird vom Energieberater noch eine
                tpn-id erstellt mit der sich die Einzelmaßnahme abschließen
                lässt und der Auszahlung nichts mehr im Weg steht. Das
                förderfähige Mindestinvestitionsvolumen liegt bei 2.000 Euro
                brutto. Der Fördersatz beträgt 20 % der förderfähigen Ausgaben.
                Die förderfähigen Ausgaben für energetische Sanierungsmaßnahmen
                von Wohngebäuden sind begrenzt auf 60.000 Euro pro Wohneinheit
                und Kalenderjahr. Durch einen Sanierungsfahrplan sind nochmals
                5% auf jede der geplanten Maßnahmen möglich.
              </p>

              <div class="info-boxed">
                <ul>
                  <li><span>Förderung</span>20%</li>
                </ul>
              </div>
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
                “ Selbst kleinere Maßnahmen sollten Sie nicht ohne Absprache
                durchführen. Sie verpassen womöglich bis zu 20% Förderung durch
                die BAFA oder KFW! ”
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
          text: "Einzelmaßnahmen",
          active: true,
        },
      ],
    };
  },
};
</script>
