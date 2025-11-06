<template>
    <nav class="main-menu" :class="addClassNeme">
        <ul>
            <li class="has-children">
                <n-link to="/">Start</n-link>
            </li>
            <li class="has-children">
                <n-link to="/leistungen">Leistungen</n-link>
            </li>
            <li>
                <n-link to="/kontakt">Kontakt</n-link>
            </li>
        </ul>
    </nav>
</template>

<script>
    export default {
        props: ["addClassNeme"]
    }
</script>