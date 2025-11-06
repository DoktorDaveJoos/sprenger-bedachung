<template>
    <div class="hero-slider">
        <swiper :options="swiperOptions">
            <!-- Hero Slider Item Start -->
            <div class="swiper-slide" v-for="(hero, index) in heros" :key="index">
                <div class="hero-slide-item bg-cover" :style="{backgroundImage: `url('${hero.imgSrc}')`}">
                    <div class="container">
                        <div class="row">
                            <div class="col-12">
                                <div class="hero-slide-content">
                                    <h4 class="subtitle">{{ hero.subTitle }}</h4>
                                    <h2 class="title" v-html="hero.title">{{ hero.title }}</h2>
                                    <p>{{ hero.desc }}</p>
                                    <n-link :to="hero.btnUrl" class="btn-link">Jetzt kontaktieren</n-link>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </swiper>

        <!-- Swiper Pagination Start -->
        <div class="swiper-pagination d-md-none"></div>
        <!-- Swiper Pagination End -->

        <!-- Swiper Navigation Start -->
        <div class="home-slider-prev swiper-button-prev d-md-flex d-none">
            <!-- <i class="icofont-long-arrow-left"></i> -->
        </div>
        <div class="home-slider-next swiper-button-next d-md-flex d-none">
            <!-- <i class="icofont-long-arrow-right"></i> -->
        </div>
        <!-- Swiper Navigation End -->
    </div>
</template>

<script>
    export default {
        data() {
            return {
                swiperOptions: {
                    loop: false,
                },
                heros: [
                    {
                        id: 1,
                        subTitle: "Hannes Jungert",
                        title: "Energieberatung<br>Ravensburg",
                        desc: "Kompetente Energieberatung rund ums Haus, Neubau und Sanierung.",
                        btnUrl: "/kontakt",
                        imgSrc: "/images/slider/landing.jpg"
                    },
                ]
            }
        },
    };
</script>