###  Q1：这一段变量的类型该如何解释？
`changes: {[propKey: string]: SimpleChange}`

整体代码如下： _(from 05_component)_

	export class VersionChildComponent implements OnChanges {
	  @Input() major: number;
	  @Input() minor: number;
	  changeLog: string[] = [];

	  ngOnChanges(changes: {[propKey: string]: SimpleChange}) {
		let log: string[] = [];
		for (let propName in changes) {
		  let changedProp = changes[propName];
		  let to = JSON.stringify(changedProp.currentValue);
		  if (changedProp.isFirstChange()) {
			log.push(`Initial value of ${propName} set to ${to}`);
		  } else {
			let from = JSON.stringify(changedProp.previousValue);
			log.push(`${propName} changed from ${from} to ${to}`);
		  }
		}
		this.changeLog.push(log.join(', '));
	  }
	}

***

###  Q2 ：*ngFor的渲染方式
当绑定对象变化时，渲染是增量的还是每次全部重新渲染？如果对象多的话性能是否会递减？

部分代码如下： _(from 05_component)_

    <li *ngFor="let event of history">{{event}}</li>
    ...
    missionService.missionConfirmed$.subscribe(
      astronaut => {
        this.history.push(`${astronaut} confirmed the mission`);
    });
    