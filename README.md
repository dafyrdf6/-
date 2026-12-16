<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Daflyght 3D</title>
<style>
* { margin:0; padding:0; box-sizing:border-box; }
body {
  overflow:hidden;
  background:#05070c;
  font-family:Inter,Arial,sans-serif;
}
#ui {
  position:absolute;
  top:35px;
  left:40px;
  color:white;
  z-index:2;
  pointer-events:none;
}
h1 {
  font-size:32px;
  font-weight:300;
  letter-spacing:5px;
}
p { color:#929bad; margin-top:10px; }
.badge {
  display:inline-block;
  margin-top:18px;
  padding:9px 16px;
  border:1px solid #526bff88;
  border-radius:30px;
  color:#aabaff;
  font-size:11px;
  letter-spacing:2px;
}
canvas { display:block; }
#hint {
  position:absolute;
  bottom:25px;
  width:100%;
  text-align:center;
  color:#66718a;
  font-size:11px;
  letter-spacing:2px;
  pointer-events:none;
}
</style>
</head>
<body>

<div id="ui">
  <h1>DAFLYGHT</h1>
  <p>Beyond the dimensions.</p>
  <div class="badge">3D EXPERIENCE</div>
</div>

<div id="hint">DRAG TO ROTATE · SCROLL TO ZOOM</div>

<script type="module">
import * as THREE from
'https://cdn.jsdelivr.net/npm/three@0.170.0/build/three.module.js';

import { OrbitControls } from
'https://cdn.jsdelivr.net/npm/three@0.170.0/examples/jsm/controls/OrbitControls.js';

const scene = new THREE.Scene();
scene.background = new THREE.Color(0x05070c);
scene.fog = new THREE.FogExp2(0x05070c, 0.035);

const camera = new THREE.PerspectiveCamera(
  60, innerWidth / innerHeight, 0.1, 1000
);
camera.position.set(0, 1, 8);

const renderer = new THREE.WebGLRenderer({antialias:true});
renderer.setSize(innerWidth,innerHeight);
renderer.setPixelRatio(Math.min(devicePixelRatio,2));
renderer.toneMapping = THREE.ACESFilmicToneMapping;
document.body.appendChild(renderer.domElement);

const controls = new OrbitControls(camera,renderer.domElement);
controls.enableDamping = true;
controls.autoRotate = true;
controls.autoRotateSpeed = 0.7;

// Lumières
scene.add(new THREE.AmbientLight(0x6677ff,1.2));

const light = new THREE.PointLight(0x4166ff,40,30);
light.position.set(3,3,4);
scene.add(light);

// Noyau central
const core = new THREE.Group();
scene.add(core);

const sphere = new THREE.Mesh(
  new THREE.IcosahedronGeometry(1.35,5),
  new THREE.MeshPhysicalMaterial({
    color:0x142d83,
    metalness:0.8,
    roughness:0.2,
    emissive:0x102cff,
    emissiveIntensity:0.5,
    wireframe:false
  })
);
core.add(sphere);

// Structure filaire
const wire = new THREE.Mesh(
  new THREE.IcosahedronGeometry(1.42,2),
  new THREE.MeshBasicMaterial({
    color:0x58aaff,
    wireframe:true,
    transparent:true,
    opacity:0.3
  })
);
core.add(wire);

// Anneaux orbitaux
const rings = [];
for(let i=0;i<3;i++){
  const ring = new THREE.Mesh(
    new THREE.TorusGeometry(2+i*0.3,0.008,8,180),
    new THREE.MeshBasicMaterial({
      color:i===1?0x9c6cff:0x398cff,
      transparent:true,
      opacity:0.7
    })
  );
  ring.rotation.x=Math.PI/2+i*0.55;
  ring.rotation.y=i*0.8;
  core.add(ring);
  rings.push(ring);
}

// Étoiles
const count=1800;
const positions=new Float32Array(count*3);

for(let i=0;i<count;i++){
  positions[i*3]=(Math.random()-0.5)*35;
  positions[i*3+1]=(Math.random()-0.5)*35;
  positions[i*3+2]=(Math.random()-0.5)*35;
}

const starGeometry=new THREE.BufferGeometry();
starGeometry.setAttribute(
  'position',new THREE.BufferAttribute(positions,3)
);

const stars=new THREE.Points(
  starGeometry,
  new THREE.PointsMaterial({
    color:0x9dbaff,
    size:0.025,
    transparent:true,
    opacity:0.8
  })
);
scene.add(stars);

// Animation
function animate(){
  requestAnimationFrame(animate);

  const t=performance.now()*0.001;
  core.rotation.y=t*0.15;
  core.rotation.x=Math.sin(t*0.2)*0.12;

  wire.rotation.y=-t*0.12;
  wire.rotation.x=t*0.08;

  rings.forEach((ring,i)=>{
    ring.rotation.z=t*(0.08+i*0.035);
  });

  stars.rotation.y=t*0.008;

  controls.update();
  renderer.render(scene,camera);
}
animate();

addEventListener('resize',()=>{
  camera.aspect=innerWidth/innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(innerWidth,innerHeight);
});
</script>
</body>
</html>
