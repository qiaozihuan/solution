需要对每个加入点找到，他之前最近的激活状态下且等级比他小的点。

我们考虑对每个点维护，若其处于激活状态，左侧最近的激活状态下等级比他小的点。这样加入点 $i$，先看 $i-1$ 等级是否比他小，是则直接连边，否则在链上倍增跳即可。

考虑维护这个东西，首先找到 $i$ 撤销的操作 $x$，则 $(x,i)$ 中没有等级更小且被激活的点，那么既然 $x$ 原处于激活状态，$x-1$ 必然处于激活状态，你从 $x-1$ 开始倍增跳到首个比 $i$ 等级小的即可，倍增容易动态维护。

```cpp
const int N=3e5+5,T=18;

int n,a[N],lv[N];
int f[N][T];

int get(int x,int v){
	if(lv[x]<v)return x;
	per(t,T-1,0)if(lv[f[x][t]]>=v)x=f[x][t];
	return f[x][0];
}

void INIT(){}
void MAIN(){
	read(n);
	rep(i,1,n){
		read(a[i]);
		if(a[i]>0)lv[i]=0;
		else{
			lv[i]=-a[i];
			int x=get(i-1,lv[i]);
			int y=get(x-1,lv[i]);
			f[i][0]=y;
			repl(t,1,T)f[i][t]=f[f[i][t-1]][t-1];
		}
		int x=get(i,1);
		put(x?a[x]:0);
	}
}
```
