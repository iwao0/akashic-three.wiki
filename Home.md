## OrbitControlsの使用方法

次のコマンドでgame.jsonにOrbitControlsへのパスを追加します。

```sh
npx @iwao0/akashic-three add OrbitControls
```

サンプルのScene3D.tsでは、次のように編集することで使用できるようになります。

```javascript
import * as THREE from "three";
import { OrbitControls } from "three/examples/jsm/controls/OrbitControls";

export class Scene3D extends THREE.Scene {
	renderer: THREE.WebGLRenderer;
	camera: THREE.PerspectiveCamera;
	box: THREE.Mesh;
	// プロパティを追加
	controls: OrbitControls;

	constructor(renderer: THREE.WebGLRenderer) {
		super();
		this.renderer = renderer;

		// カメラを作成
		this.camera = new THREE.PerspectiveCamera(
			45,
			g.game.width / g.game.height
		);
		this.camera.position.set(0, 0, 3);

		// ライトを作成
		const ambientLight = new THREE.AmbientLight(0xFFFFFF, 1.0);
		this.add(ambientLight);

		// 箱を作成
		const geometry = new THREE.BoxGeometry(1, 1, 1);
		const material = new THREE.MeshNormalMaterial();
		this.box = new THREE.Mesh(geometry, material);
		this.add(this.box);

		// OrbitControlsを作成する
		this.controls = new OrbitControls(
			this.camera,
			this.renderer.domElement.ownerDocument.body
		);
	}

	/**
	 * 表示内容を更新する
	 */
	update(): void {
		// OrbitControlsを更新
		this.controls.update();

		this.box.rotation.y += 0.01;
		this.renderer.render(this, this.camera);
	}
}
```

## OBJLoaderの使用方法

次のコマンドでgame.jsonにOBJLoaderへのパスを追加します。

```sh
npx @iwao0/akashic-three add OBJLoader
```

game.jsonにOBJファイルへのパスを追加します。  
ここでは、"obj_file"というassetIdで、"models/model.obj"ファイルを登録しています。

```javascript
{
	"assets": {
		"obj_file": {
			"type": "text",
			"path": "models/model.obj"
		}
	}
}
```

サンプルのScene3D.tsでは、次のように編集することで使用できるようになります。

```javascript
import * as THREE from "three";
import { OBJLoader } from "three/examples/jsm/loaders/OBJLoader";

export class Scene3D extends THREE.Scene {
	renderer: THREE.WebGLRenderer;
	camera: THREE.PerspectiveCamera;
	box: THREE.Mesh;

	// 1番目の引数にakashicのg.Sceneを追加
	// アセットのロード時に使用する
	constructor(scene: g.Scene, renderer: THREE.WebGLRenderer) {
		super();
		this.renderer = renderer;

		// カメラを作成
		this.camera = new THREE.PerspectiveCamera(
			45,
			g.game.width / g.game.height
		);
		this.camera.position.set(0, 0, 3);

		// ライトを作成
		const ambientLight = new THREE.AmbientLight(0xFFFFFF, 1.0);
		this.add(ambientLight);

		// 箱を作成
		const geometry = new THREE.BoxGeometry(1, 1, 1);
		const material = new THREE.MeshNormalMaterial();
		this.box = new THREE.Mesh(geometry, material);
		this.add(this.box);

		// OBJファイルをテキスト形式でロード
		const textAsset = scene.asset.getTextById("obj_file");
		// OBJ形式のテキストをパースし、3Dオブジェクトを作成する
		const objLoader = new OBJLoader();
		const obj = objLoader.parse(textAsset.data);
		obj.scale.set(0.1, 0.1, 0.1); // 表示サイズの調整
		obj.position.set(2, 0, 0); // 表示場所の調整
		this.add(obj);
	}

	/**
	 * 表示内容を更新する
	 */
	update(): void {
		this.box.rotation.y += 0.01;
		this.renderer.render(this, this.camera);
	}
}
```

## テクスチャをロードする

```javascript
	loadTexture(scene: g.Scene, assetId: string): THREE.CanvasTexture | null {
		const image = scene.asset.getImageById(assetId);
		if (!image) {
			return null;
		}
		const surface = image.asSurface();
		if (!surface) {
			return null;
		}
		return new THREE.CanvasTexture(surface._drawable);
	}
```
