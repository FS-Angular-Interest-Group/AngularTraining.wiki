###  [[语法-Q1]]：变量解释 `changes: {[propKey: string]: SimpleChange}`

###  Q2 ：*ngFor的渲染方式
当绑定对象变化时，渲染是增量的还是每次全部重新渲染？如果对象多的话性能是否会递减？

部分代码如下： _(from 05_component)_

    <li *ngFor="let event of history">{{event}}</li>
    ...
    missionService.missionConfirmed$.subscribe(
      astronaut => {
        this.history.push(`${astronaut} confirmed the mission`);
    });
    