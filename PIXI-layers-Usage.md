* 如果需要对group间进行排序, 需要设置`stage.group.enableSort = true`
但是`PIXI.Stage`的类型说明中没有`group.enableSort`, 需要强制忽略掉类型:
```typescript
const stage = this.app.stage as any
stage.group.enableSort = true
```

* PIXI的group内的Container进行排序时, zOrder小的在大的上面;但是group间排序则相反, 大的在小的上面.

* group据文档说是全局的变量