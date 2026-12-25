## 题意：

[P6287](https://www.luogu.com.cn/problem/P6287)

题目很清晰，自己看。~~绝对不是因为我懒。~~

## 思路：

设当前路径 $f1$ 魔力值为 $\frac{p}{q}$，点 $x$ 与相邻。

若要把 $x$ 放进 $f1$ 中时，需满足 $\frac{p}{q}>\frac{p x}{q+1}$。

这可以看出 $x>1$ 时，$x$ 都不因该放入路径中。那么，其实只需判断是否有 $a_i=1$。若有，答案为最长的 $a_i=1$ 链的长度分之一；若没有，答案为最小的 $a_i$ 分之一。

~~难道这道紫题这么简单？~~

显然可以想到 HACK 数据。
```
in:
3
1 2
2 3
1 2 1
```
```
out:
2/3
```

这时中间的 $2$ 放入两个 $1$ 链中是最优的。

考虑中间一点的 $x$ 连接 $f1$ 路径和 $f2$ 路径。

设路径 $f1$ 和 $f2$ 的魔力值分别为 $\frac{p_1}{q_1}$ 和 $\frac{p_2}{q_2}$。

若要让 $x$ 连接 $f1$ 和 $f2$ 时，需满足 $\frac{p_1 p_2 a_x}{q_1+q_2+1}<\min\{\frac{p_1}{q_1},\frac{p_2}{q_2}\}$。

所以 $a_x\le 2$。

$a_x=2$ 时，当且仅当 $p_1=p_2=1$，$q_1=q_2$。

## 得出结论：

若树上没有 $a_i=1$ 有，答案为最小的 $a_i$ 分之一。

若有时，再判断时否有 $a_i=2$ ，若没有，答案为最长的 $a_i=1$ 链的长度分之一；若有，答案还要与 $a_i=2$ 的点所连成的路径的魔力值取最小值。

## 方法：

下文中的 $1$ 链为 $a_i=1$ 的点连成的链。

先枚举只取每一个点的魔力值。

再用树形 dp，加上换根求出以每个 $a_i=1$ 的点为起点的 $1$ 链，并更新魔力值。

若只是求最长的 $1$ 链当然不用换根，但这里需要为合并 $a_i=2$ 连接的两条 $1$ 链做预处理，否则时间复杂度会被卡成 $O(n^2)$。

最后枚举每个 $a_i=2$ 的点，暴力合并其两边的最长和次长 $1$ 链，更新魔力值。

注意：

有 $a_i$ 的情况，在 dp 是可能不止一棵树，而是一个森林。

献上代码，时间复杂度为 $O(n)$，评测总用时 $1.23$ 秒，~~当前最优解~~。

## code

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e6+1;
int n,fm=1e9,fz=1;
int res[N];
int read(){
	char c;
	int x,f=1;
	while(c=getchar(),c<'0'||c>'9')if(c=='-') f=-1;
	x=c-'0';
	while(c=getchar(),c>='0'&&c<='9') x=x*10+c-'0';
	return x*f;
}
struct Edge{
	int to,next;
}e[N<<1];
int head[N],tot;
void add(int x,int y){		//链式前向星
	tot++;
	e[tot].to=y;
	e[tot].next=head[x];
	head[x]=tot;
}
int a[N];
bool check(double x,double y){
	double res1=(double)(1.0*y/x);
	double res2=(double)(1.0*fm/fz);
	return res1<res2;
}
int d1[N],d2[N],g[N];
void dfs1(int x,int fa){
	for(int y=head[x]; y; y=e[y].next){
		if(e[y].to==fa||a[e[y].to]>1) continue;
		dfs1(e[y].to,x);
		int temp=d1[e[y].to]+1;
		if(d1[x]<temp){
			d2[x]=d1[x];
			d1[x]=temp;
		}else if(d2[x]<temp) d2[x]=temp;
	}
	if(!d1[x]) d1[x]=1;
}
void dfs2(int x,int fa){
	if(!fa){
		res[x]=d1[x];g[x]=1;
		if(check(res[x],1)) fz=res[x],fm=1;
	}else{
		if(d1[x]+1==d1[fa]) g[x]=max(d2[fa],g[fa])+1;
		else g[x]=max(d1[fa],g[fa])+1;
		res[x]=max(d1[x],g[x]);
		if(check(res[x],1)) fz=res[x],fm=1;
	}
	for(int y=head[x]; y; y=e[y].next){
		if(e[y].to==fa||a[e[y].to]>1) continue;
		dfs2(e[y].to,x);
	}
}
void doit(int x){
	for(int y=head[x]; y; y=e[y].next){
		if(a[e[y].to]!=1) continue;
		int temp=res[e[y].to];
		if(temp>d1[x]){
			d2[x]=d1[x];
			d1[x]=temp;
		}else if(temp>d2[x]) d2[x]=temp;
	}
	if(check(d1[x]+d2[x]+1,2)) fm=2,fz=d1[x]+d2[x]+1;
}
int main(){
	n=read();
	for(int i=1; i<n; i++){
		int x=read(),y=read();
		add(x,y),add(y,x);
	}
	for(int i=1; i<=n; i++) a[i]=read();
	for(int i=1; i<=n; i++)		//枚举只取单一点
		if(check(1,a[i])) fz=1,fm=a[i];
	for(int i=1; i<=n; i++)		//树形dp
		if(a[i]==1&&!res[i]) dfs1(i,0),dfs2(i,0);	//去重保障时间复杂度的正确行
	for(int i=1; i<=n; i++)		//暴力合并
		if(a[i]==2) doit(i);
	if(!(fz&1)&&fm==2) fz>>=1;
	printf("%d/%d",fm,fz);
}
```
