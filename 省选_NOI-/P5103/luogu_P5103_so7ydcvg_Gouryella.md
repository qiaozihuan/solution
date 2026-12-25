这里介绍一种使用无旋 Treap，不需要修改坐标系就行的方法。

和其它题解的思路一样，这里需要离线处理，从后到前遍历每次地层运动，将向上运动视为向下运动。

这样就相当于去找最后的每块地面是最开始的第几层地层，重要的是，这能搞掉风化这个毒瘤条件。

我们将每块最后的地面视作在平面直角坐标系上的在 $X$ 轴上，即 $y=0$ 的点。

然后能发现每次地层运动就是将在一条斜率为 $1$ 或 $-1$ 的直线的上面的点向左下和右下移动。

因为只有线上方的点才会移动，这样如果每个点之间连线，就会只有斜坡和平地的形状出现。（有点抽象但我也只能这样描述了，可以结合其它题解理解）

也就是说每次断层移动就只会移动一段编号连续的点。（如果出现向内凹的陡崖就不行了）

于是乎直接按斜率切割平衡树修改，然后再合并就行了。

最后答案就是每个点的深度

~~压了只有 90 行。~~

代码：

```cpp

#include<bits/stdc++.h>
using namespace std;
#define int long long
const int MaxN=200000;
mt19937 rander(chrono::steady_clock::now().time_since_epoch().count());
struct Node{
	int x,y,lx,ly;
	int heap;
	int lc,rc;
}tree[MaxN+1];
void PushDown(int u){
	if(tree[u].lx){
		tree[tree[u].lc].x+=tree[u].lx,tree[tree[u].rc].x+=tree[u].lx;
		tree[tree[u].lc].lx+=tree[u].lx,tree[tree[u].rc].lx+=tree[u].lx;
		tree[u].lx=0;
	}
	if(tree[u].ly){
		tree[tree[u].lc].y+=tree[u].ly,tree[tree[u].rc].y+=tree[u].ly;
		tree[tree[u].lc].ly+=tree[u].ly,tree[tree[u].rc].ly+=tree[u].ly;
		tree[u].ly=0;
	}
}
pair<int,int>Split(int u,int x,int k){
	if(!u)return make_pair(0,0);
	PushDown(u);
	if(tree[u].x+k*tree[u].y<=x){
		auto pi=Split(tree[u].rc,x,k);
		tree[u].rc=pi.first;
		return make_pair(u,pi.second);
	}else{
		auto pi=Split(tree[u].lc,x,k);
		tree[u].lc=pi.second;
		return make_pair(pi.first,u);
	}
}
int Merge(int u,int v){
	if(!u||!v)return u+v;
	if(tree[u].heap<tree[v].heap){
		PushDown(u);
		tree[u].rc=Merge(tree[u].rc,v);
		return u;
	}else{
		PushDown(v);
		tree[v].lc=Merge(u,tree[v].lc);
		return v;
	}
}
int n,q;
struct Move{int x,d,l;}a[MaxN+1];
void PDfs(int u){
	if(!u)return;
	PushDown(u);
	PDfs(tree[u].lc);
	PDfs(tree[u].rc);
}
void Solve(){
	cin>>n>>q;
	int root=0;
	for(int u=1;u<=n;u++){
		tree[u].x=u,tree[u].y=0,tree[u].lx=0,tree[u].ly=0;
		tree[u].heap=rander();
		tree[u].lc=0,tree[u].rc=0;
		root=Merge(root,u);
	}
	for(int i=1;i<=q;i++)cin>>a[i].x>>a[i].d>>a[i].l;
	for(int i=q;i>=1;i--){
		if(a[i].d==1){
			auto pi=Split(root,a[i].x,1);
			tree[pi.first].lx-=a[i].l,tree[pi.first].ly+=a[i].l;
			tree[pi.first].x-=a[i].l,tree[pi.first].y+=a[i].l;
			root=Merge(pi.first,pi.second);
		}else{
			auto pi=Split(root,a[i].x,-1);
			tree[pi.second].lx+=a[i].l,tree[pi.second].ly+=a[i].l;
			tree[pi.second].x+=a[i].l,tree[pi.second].y+=a[i].l;
			root=Merge(pi.first,pi.second);
		}
	}
	PDfs(root);//记得下放所有懒标记
	for(int i=1;i<=n;i++)cout<<tree[i].y<<'\n';
}
#undef int
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	Solve();
	return 0;
}

```
