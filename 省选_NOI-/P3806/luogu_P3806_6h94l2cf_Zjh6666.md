# 边分治
## 算法介绍
**边分治**与点分治类似，都是一种树上分治算法。  
点分治是通过每次寻找树的重心，将一个树分为多个部分，并继续分治下去。边分治则是通过每次寻找**中心边**，将一个树分为两个部分，在对两个部分分别进行分治。
## 正确性证明
### 前置
可以证明：在节点度数均不超过 $$a$$ 时，存在一条中心边，将树分为两个不超过 $$\frac{a-1}{a}n$$ 的子树，利用这一点可以进行边分治。  
**证明**：如图，随意选取一条边 $$(u,v)$$。假设 $$u$$ 一侧的子树大小 $$\ge\frac{a-1}{a}n$$，则 $$v$$ 一侧的子树大小 $$\le\frac{a}{n}$$。由于 $$u$$ 的子树的大小之和 $$\ge\frac{a-1}{a}n$$，且至多有 $$a-1$$ 个子树，假设最大的那一颗子树的根为 $$x$$，那么它的大小 $$\ge\frac{n}{d}$$，选取边 $$(u,x)$$，则分成的两颗子树大小之差是单调下降的。反复这个过程就能找到中心边。  
![](https://cdn.luogu.com.cn/upload/image_hosting/5dze7tvi.png)
### 做法
但是当度数的上限很大时（如菊花图），可以通过添加虚点虚边，将原树改造为一颗度数 $$\le3$$ 树，而且满足对于原树中的路径 $$(x,y)$$ ，改造后的树上的路径 $$(x_1,y_1)$$所包含的边就是原树上路径 $$(x,y)$$ 所包含的边加上若干条虚边。因此，可以进行边分治。
#### 虚边建法：
对每个儿子建一个虚点，这些虚点之间相互连边，第一个虚点与父亲连边。   
![](https://cdn.luogu.com.cn/upload/image_hosting/dc9rmqlk.png)   
变成  
![](https://cdn.luogu.com.cn/upload/image_hosting/efwemygm.png)
## 代码实现

```cpp
#include<bits/stdc++.h>
using namespace std;
struct eg{
	int t,v,id;
};
struct e{
	int xx,yy,v;
}d[40005];
vector<int>vv;
int n,m,x,y,z,sz[40005],tt,pv[40005],s1,s2;
int b[105],t[10000005],as[105],p[40005];
vector<eg>v[40005],vp[10005];
void f1(int x,int fa){
    sz[x]=1;
    for(int i=0;i<v[x].size();i++){
        if(v[x][i].t==fa||p[v[x][i].id]) continue;
        f1(v[x][i].t,x),sz[x]+=sz[v[x][i].t];
    }
    return;
}
int f2(int x,int fa,int nm){
    for(int i=0,pp;i<v[x].size();i++){
        if(v[x][i].t==fa||p[v[x][i].id]) continue;
        pp=f2(v[x][i].t,x,nm);
        if(sz[v[x][i].t]<2*(nm+1)/3&&nm-sz[v[x][i].t]<=2*(nm+1)/3) return v[x][i].id;
        if(pp) return pp;
    }
    return 0;
}
void f(int x,int fa,int ds){
	for(int i=1;i<=m;i++) if(ds<=b[i]&&b[i]-ds<=1e7&&t[b[i]-ds]) as[i]=1;
	for(int i=0;i<v[x].size();i++){
		if(v[x][i].t==fa||p[v[x][i].id]) continue;
		f(v[x][i].t,x,ds+v[x][i].v);
	}
	return;
}
void ff(int x,int fa,int ds){
	if(ds<=1e7) t[ds]=1,vv.push_back(ds);
	for(int i=0;i<v[x].size();i++){
		if(v[x][i].t==fa||p[v[x][i].id]) continue;
		ff(v[x][i].t,x,ds+v[x][i].v);
	}
	return;
}
void bfz(int x){
	if(!x) return;
	p[x]=p[x&1]=1;
	ff(d[x].yy,d[x].xx,0);
	t[0]=t[d[x].v]=1;
	f(d[x].xx,d[x].yy,d[x].v),t[d[x].v]=0;
	for(int i=0;i<vv.size();i++) t[vv[i]]=0;
	vv.clear(); 
	f1(d[x].xx,d[x].yy),bfz(f2(d[x].xx,d[x].yy,sz[d[x].xx]));
	f1(d[x].yy,d[x].xx),bfz(f2(d[x].yy,d[x].xx,sz[d[x].yy]));
	return;
}
void dfs(int x,int fa){
	if(vp[x].size()==1&&fa) return;
	pv[x]=x;
	for(int i=0;i<vp[x].size();i++){
		if(vp[x][i].t==fa) continue;
		v[pv[x]].push_back({++n,0,++tt}),v[n].push_back({pv[x],0,++tt}),pv[x]=n;
		v[n].push_back({vp[x][i].t,vp[x][i].v,++tt}),v[vp[x][i].t].push_back({n,vp[x][i].v,++tt});
		dfs(vp[x][i].t,x);
	}
	return;
}
int main(){
    ios::sync_with_stdio(false);
    cin>>n>>m;
    for(int i=1;i<n;i++){
    	cin>>x>>y>>z;
		vp[x].push_back({y,z}),vp[y].push_back({x,z});	
	}
	dfs(1,0);
	for(int i=1;i<=n;i++) for(int j=0;j<v[i].size();j++) d[v[i][j].id]={i,v[i][j].t,v[i][j].v};
    for(int i=1;i<=m;i++) cin>>b[i];
	f1(1,0),t[0]=1;
	bfz(f2(1,0,n));
	for(int i=1;i<=m;i++){
		if(as[i]) cout<<"AYE\n";
		else cout<<"NAY\n";
	}
    return 0;
}
```
跑得挺快的，最慢的点不到 $$60ms$$ 。
