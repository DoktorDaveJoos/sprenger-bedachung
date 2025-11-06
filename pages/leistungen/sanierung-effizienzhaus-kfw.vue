<template>
  <div class="main-container">
    <TheHeaderTwo />

    <OffCanvasMobileMenu />

    <Breadcrumb :items="items" title="Sanierung Effizienzhaus KFW" />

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
              <h1 class="project-details-title">Aus Alt mach Neu!</h1>
              <p>
                Statt eine Sanierung Schritt für Schritt über die nächsten Jahre
                umzusetzen kann diese auch mit einem Mal durchgeführt werden.
                Was sich finanziell für den Besitzer auszahlt, da in großer
                Fülle Fördermittel für die Sanierung bereitstehen. Allerdings
                müssen hierfür die Gesetzgebungen aus dem Gebäude-Energie-Gesetz
                erfüllt werden.
                <br />
                <br />
                Folgende KFW Effizienhäuser sind anzustreben:
              </p>

              <div class="info-boxed">
                <ul>
                  <li>Effizienzhaus Denkmal oder Denkmal EE</li>
                  <li>Effizienzhaus 100 oder 100 EE</li>
                  <li>Effizienzhaus 85 oder 85 EE</li>
                  <li>Effizienzhaus 70 oder 70 EE</li>
                  <li>Effizienzhaus 55 oder 55 EE</li>
                  <li>Effizienzhaus 40 oder 40 EE</li>
                </ul>
              </div>

              <p class="mt-10">
                Das Kürzel EE sagt aus, dass mindestens 55% der Energie aus
                erneuerbaren Quellen bezogen wird. Die Förderung orientiert sich
                am erreichten Standard und an der Anzahl der geplanten
                Wohneinheiten. Die Förderung kann dann auch noch als
                Tilgungszuschuss eines KFW- Kredits oder in Höhe eines
                Zuschusses ausbezahlt werden. Ich unterstütze Sie gerne bei der
                Baubegleitung. Diese wird in vielen Fällen gefördert: Die KfW
                übernimmt 50 % der Kosten, maximal 4.000 Euro. Bei der
                Baubegleitung wird die Baustelle mehrmals kontrolliert und der
                Baufortschritt dokumentiert. Der Energieeinsparnachweis wird als
                abschließende Dokumentation für die KFW erbracht und muss nicht
                vom Architekten oder Bauträger bezogen werden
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
          text: "Sanierung Effizienzhaus KFW",
          active: true,
        },
      ],
    };
  },
};
</script>
