# 3Dモデルのロード

- 3Dモデルのファイルは`public`フォルダに設置する（`src/assets/` だとロードできない）
- `obj, mtl`と`gltf`でロード方法が異なる

## obj, mtlのロード

```
<a-assets>
  <a-asset-item id="sample_obj" src="/samlple_obj/sample.obj" />
  <a-asset-item id="sample_mtl" src="/samlple_obj/sample.mtl" />
</a-assets>
<a-scene>
  <a-entity obj-model="obj: #sample_obj; mtl: #sample_mtl;" />
</a-scene>
```

## gltfのロード

gltf形式は、a-assetsで定義してid指定でロードすることができないため、直接パス指定してロードする
```
<a-scene>
  <a-entity gltf-model="/sample_gltf/sample.gltf" />
</a-scene>
```
