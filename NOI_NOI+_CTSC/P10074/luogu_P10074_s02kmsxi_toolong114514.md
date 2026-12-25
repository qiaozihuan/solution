# P10074 [GDKOI2024 普及组] 刷野 III 题解
说句闲话：在 GDKOI2024 现场只写了一档特殊性质，居然还爆了，一分不得，~~太菜了~~。
## 题面大意
[传送门。](https://www.luogu.com.cn/problem/P10074)
## 解题思路
### $10\%$（第一档部分分）
~~容易发现乱搞就行。~~
### 另外的 $20\%$（第二档部分分）
我们发现所有的 $a_i$ 相等，那么直接打 $m\cdot a_i$ 次就行。
### $50\%$（第三档部分分）
我们知道哪些怪物死亡，那么可以知道当前存活的怪物的情况。

如果想要刀掉某只存活的怪物，那么钦定一个血量，刀掉所有比它大的怪物，再击杀一个一定会死，这样才是最坏情况。

我们已知每只怪物最初的血量，每次钦定血量杀怪，都会把活着的减血。剩余的血量是可以计算的。

钦定的血量一定是逐渐递增的，而且正好是某个怪物的当前血量，否则一定不会更优。

因此，我们尝试对 $a$ 从小到大排序，再来分析策略。

每次钦定怪物的时候，要考虑两件事：

- 上一次钦定了哪个血量？
- 这一次的代价？

上一次钦定的血量是比这次钦定的血量小的，上文已有论述。这也是我们对 $a$ 排序的依据。

我们对钦定的血量，最多把比这个多的怪物都打一遍，再打一个一定会死。

定义 $f_{i,j}$ 为对于前 $i$ 个怪，杀了 $j$ 个怪，且杀死了初始血量小于等于 $a_i$ 怪物的最小代价。

得到状态转移方程如下

$$f_{i,j}=\min_{k<i}\{f_{k,j-1}+(a_i-a_k)(n-i+1)\}$$

直接暴力枚举转移，时间复杂度约为 $O(n^2m)$，可以通过 $1\le m\le n\le500$ 的数据，拿到 $50\%$ 的分数。卡常卡的好的情况下，甚至可以拿到 $80$ 到 $90$ 分，甚至直接满分：[来源](https://www.luogu.com.cn/discuss/805313)以及[提交记录](https://www.luogu.com.cn/record/155161258)。

核心转移代码：
```cpp
for(int i=1;i<=n;i++){
	for(int j=1;j<=n&&j<=m;j++){
		for(int k=0;k<i;k++){
			f[i][j]=min(f[i][j],f[k][j-1]+(a[i]-a[k])*(n-i+1));
		}
	}
}
for(int i=1;i<=n;i++){
	ans=min(ans,f[i][m]);
}

```

### 正解
刚才的 DP 式子可以斜率优化。

将状态转移方程写作以下形式：

$$f_{i,j}=\min_{k<i}\{-a_k\cdot (n-i+1)+f_{i,j-1}\}+a_i\cdot(n-i+1)$$
令 $k'=-a_k$，$x=n-i+1$，$b'=f_{i,j-1}$，则原式写作：

$$f_{i,j}=\min_{k<i}\{k'x+b'\}+a_i\cdot(n-i+1)$$

那么问题转化成了若干条直线，在指定横坐标下，纵坐标的最小值。

考虑用[李超线段树](https://oi-wiki.org/ds/li-chao-tree/)维护（不会的点蓝字了解）。

总的时间复杂度约为 $O(nm\log{n})$，可以通过本题。
## 参考代码
```cpp
#include<iostream>
#include<cmath>
using namespace std;
const int N=2e5+10;
struct node{
	int l,r,fa[600];
}bl[500];
int find(int x,int num){
	if(bl[num].fa[x]==x) return x;
	else return bl[num].fa[x]=find(bl[num].fa[x],num); 
}
void connect(int x,int y,int num){
	bl[num].fa[find(x,num)]=find(y,num);
}
int len,cnt;
int n,q;
int a[N],blo[N];
void build(){
	len=sqrt(n);
	for(int i=1;i<=n;i+=len){
		cnt++;
		bl[cnt].l=i;
		bl[cnt].r=min(i+len-1,n);
		for(int j=bl[cnt].l;j<=bl[cnt].r;j++){
			blo[j]=cnt;
		}
		for(int j=1;j<=bl[cnt].r-bl[cnt].l+101;j++){
			bl[cnt].fa[j]=j;
		}
		for(int j=1;j<=bl[cnt].r-bl[cnt].l+1;j++){
			connect(j,a[j+bl[cnt].l-1]+bl[cnt].r-bl[cnt].l+1,cnt);
		}
	}
}
int tmp[505];
void upd(int x,int y,int v1,int v2){
	int ql=blo[x],qr=blo[y];
	if(x==y){
		for(int i=1;i<=bl[ql].r-bl[ql].l+1;i++){
			tmp[i]=find(i,ql);
		}
		for(int i=x-bl[ql].l+1;i<=y-bl[ql].l+1;i++){
			if(tmp[i]==v1+bl[ql].r-bl[ql].l+1) tmp[i]=v2+bl[ql].r-bl[ql].l+1;
		}
		for(int i=1;i<=bl[ql].r-bl[ql].l+101;i++){
			bl[ql].fa[i]=i;
		}
		for(int i=1;i<=bl[ql].r-bl[ql].l+1;i++){
			connect(i,tmp[i],ql);
		}
		return;
	}
	for(int i=ql+1;i<qr;i++){
		if(v1+bl[i].r-bl[i].l+1!=find(v1+bl[i].r-bl[i].l+1,i)) continue;
		if(v2+bl[i].r-bl[i].l+1==find(v2+bl[i].r-bl[i].l+1,i)){
			connect(v1+bl[i].r-bl[i].l+1,v2+bl[i].r-bl[i].l+1,i);
		}else{
			bl[i].fa[v1+bl[i].r-bl[i].l+1]=v2+bl[i].r-bl[i].l+1;
			bl[i].fa[v2+bl[i].r-bl[i].l+1]=v2+bl[i].r-bl[i].l+1;
		}
	}
	for(int i=1;i<=bl[ql].r-bl[ql].l+1;i++){
		tmp[i]=find(i,ql);
	}
	for(int i=x-bl[ql].l+1;i<=bl[ql].r-bl[ql].l+1;i++){
		if(tmp[i]==v1+bl[ql].r-bl[ql].l+1) tmp[i]=v2+bl[ql].r-bl[ql].l+1;
	}
	for(int i=1;i<=bl[ql].r-bl[ql].l+101;i++){
		bl[ql].fa[i]=i;
	}
	for(int i=1;i<=bl[ql].r-bl[ql].l+1;i++){
		connect(i,tmp[i],ql);
	}

	for(int i=1;i<=bl[qr].r-bl[qr].l+1;i++){
		tmp[i]=find(i,qr);
	}
	for(int i=1;i<=y-bl[qr].l+1;i++){
		if(tmp[i]==v1+bl[qr].r-bl[qr].l+1) tmp[i]=v2+bl[qr].r-bl[qr].l+1;
	}
	for(int i=1;i<=bl[qr].r-bl[qr].l+101;i++){
		bl[qr].fa[i]=i;
	}
	for(int i=1;i<=bl[qr].r-bl[qr].l+1;i++){
		connect(i,tmp[i],qr);
	}	
}
int main(){
	ios::sync_with_stdio(false);
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>a[i];
	}
	build();
	cin>>q;
	while(q--){
		int ll,rr,xx,yy;
		cin>>ll>>rr>>xx>>yy;
		upd(ll,rr,xx,yy);
	}
	for(int i=1;i<=cnt;i++){
		for(int j=1;j<=bl[i].r-bl[i].l+1;j++){
			cout<<find(j,i)-(bl[i].r-bl[i].l+1)<<" ";
		}
	}
	return 0;
}
```
和直线方程相关的部分要开 ```__int128```，不然有 ```WA``` 的可能！

[本代码可以通过洛谷的评测。](https://www.luogu.com.cn/record/162538076)
## 后记
这是一道相当有实力的 DP 题，“钦定血量”的思路反常规，思考量较大，不易在考场上写出来。

~~懒癌晚期，GDKOI 过去了半年才来补题。~~

Written by [toolong114514](www.luogu.com/user/toolong114514) on 2024/6/19.
