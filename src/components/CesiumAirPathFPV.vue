<template>
    <div id="cesiumContainer"></div>
</template>

<script setup>
import { onMounted } from 'vue'
import * as Cesium from 'cesium'
import '../Widgets/widgets.css'
import CesiumNavigation from "cesium-navigation-es6"

let viewer = null
let aircraftEntity = null

onMounted(async () => {
    viewer = new Cesium.Viewer('cesiumContainer', {
        geocoder: false,
        homeButton: false,
        sceneModePicker: false,
        navigationHelpButton: false,
        infoBox: false,
        baseLayerPicker: false,
        animation: false,
        timeline: false,
        navigationInstructionsInitiallyVisible: false,
        fullscreenButton: false,
    })
    viewer.cesiumWidget.creditContainer.style.display = 'none' //隐藏logo图片

    const startTime = Cesium.JulianDate.now();
    const endTime = Cesium.JulianDate.addSeconds(
        startTime,
        15,
        new Cesium.JulianDate()
    )
    const flightPath = [
        Cesium.Cartesian3.fromDegrees(118.7969, 32.0603, 2000), // 南京
        Cesium.Cartesian3.fromDegrees(120.3014, 31.5742, 2000), // 无锡
        Cesium.Cartesian3.fromDegrees(120.6196, 31.2993, 2000), // 苏州
        Cesium.Cartesian3.fromDegrees(121.4737, 31.2304, 2000), // 上海
    ];
    const path = new Cesium.SampledPositionProperty()
    flightPath.forEach((position, index) => {
        const time = Cesium.JulianDate.addSeconds(
            startTime,
            index * 5,
            new Cesium.JulianDate()
        )
        path.addSample(time, position)
    })

    aircraftEntity = viewer.entities.add({
        name: 'myAircraft',
        position: path,
        orientation: new Cesium.VelocityOrientationProperty(path),
        model: {
            uri: '/3D_model/Cesium_Airplane.glb',
            scale: 10,
            maximumScale: 2000,
            minimumPixelSize: 128,
            silhouetteSize: 3
        },
        availability: 
            new Cesium.TimeIntervalCollection([
                new Cesium.TimeInterval({
                    start: startTime,
                    stop: endTime,
                })
            ]),
        path: {
            show: true,
            width: 10,
            material: new Cesium.PolylineGlowMaterialProperty({
                color: Cesium.Color.BLUE.withAlpha(0.5),
                glowPower: 0.2,
            })
        }
    })
    viewer.clock.startTime = startTime.clone()
    viewer.clock.stopTime = endTime.clone()
    viewer.clock.currentTime = startTime.clone()
    viewer.clock.clockRange = Cesium.ClockRange.LOOP_STOP
    viewer.clock.shouldAnimate = true

    viewer.scene.preUpdate.addEventListener(() => {
        let center = aircraftEntity.position.getValue(viewer.clock.currentTime);
        let orientation = aircraftEntity.orientation.getValue(
            viewer.clock.currentTime
        );
        transform = Cesium.Matrix4.fromRotationTranslation(
            Cesium.Matrix3.fromQuaternion(orientation),
            center
        );
        viewer.camera.lookAtTransform(
            transform,
            new Cesium.Cartesian3(-10, 0, 300000)
        );
    });

    const options = {
        enableCompass: true,
        enableZoomControls: true, 
    };
    new CesiumNavigation(viewer, options);

})
</script>

<style>
html,
body {
    width: 100vw;
    height: 100vh;
    margin: 0;
    padding: 0;
    overflow: hidden;
}

#app {
    width: 100vw;
    height: 100vh;
    margin: 0;
    padding: 0;
    overflow: hidden;
}

#box {
    width: 100vw;
    height: 100vh;
    margin: 0;
    padding: 0;
    overflow: hidden;
}

#cesiumContainer {
    width: 100%;
    height: 100%;
    margin: 0;
    padding: 0;
    overflow: hidden;
    position: absolute;
}


/* 
.cesium-widget-credits
 //隐藏logo图片 
    {
    display: none !important;
} */
</style>