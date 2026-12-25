## 分析
首先若 $k$ 合法，则 $k$ 到根节点的边全部向下，其余的全部向上。

维护每个点连向儿子的变的方向（上或下）。

假定当前点 $x$，$u_x$ 表示他与所有儿子的关系，若他有一儿子 $v$，方向为下则 $u_x=u_x+2^v$，否则不变，在进行求余即可。

记录 $H$ 为 $u_x$ 的和，于是 $k$ 合法，那么 $H=f_k$，$f_i$ 表示根节点到 $i$ 的边全向下，其余向上的哈希总和，可以在深搜时预处理。

考虑每个操作。

首先修改连向儿子的边很简单，对应修改 $u,H$ 即可。

可是这样不好维护连向父亲的边，于是给每个节点开一个集合 $h$ 记录一些儿子，在打上一个标记 $p$。表示 $h$ 内存的儿子，边方向为上或下。

于是修改向父亲的边，只需看一下父节点的集合，以及集合维护的边是什么方向，对应修改即可。

但加了一个 $h$，修改向儿子的边还要改 $h$。若全改出边，$p$ 打标记为 $h$ 存出边，并清空 $h$，全改入边一样，若取反，将 $p$ 取反即可。

## 代码
```cpp
//标记 1：向下  0向上 
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll mod=299999999999999837ll;
int n,k,g,x,y,fa[1000005],op,d[1000005];
ll f[1000005],c[1000005],u[1000005],H,t[1000005];
bool p[1000005];
set<int> h[1000005];
struct qq{
	int i;
	bool p;
};
vector<qq> l[1000005];
inline void MOD(ll &x){
	while(x<0)x=x+mod;
	while(x>=mod)x=x-mod;
	return ;
}
void aa(int x,int da){
	fa[x]=da;
	d[x]=d[da]+1;
	for(auto v:l[x]){
		if(v.i==da)continue;
		f[v.i]=f[x]+c[v.i];
		MOD(f[v.i]);
		if(!v.p)h[x].insert(v.i);
		else u[x]=u[x]+c[v.i];
		t[x]=t[x]+c[v.i];
		MOD(t[x]);
		MOD(u[x]);
		aa(v.i,x);
	}
	H=H+u[x];
	MOD(H);
	return ;
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cin>>n>>k>>g;
	c[0]=1;
	for(int i=1;i<n;i++){
		cin>>x>>y;
		l[x].push_back({y,1});
		l[y].push_back({x,0});
		c[i]=c[i-1]*2ll;
		MOD(c[i]);
	}
	c[n]=c[n-1]*2ll;
	MOD(c[n]);
	aa(1,0);
	if(H==f[k])cout<<"YES\n";
	else cout<<"NO\n";
	while(g--){
		cin>>op;
		if(op==1){
			cin>>x>>y;
			if(d[x]>d[y])swap(x,y);
			if(h[x].find(y)!=h[x].end()){
				h[x].erase(y);
				if(!p[x]){
					u[x]=u[x]+c[y];
					H=H+c[y];
				}
				else{
					u[x]=u[x]-c[y];
					H=H-c[y];
				}
			}
			else{
				h[x].insert(y);
				if(p[x]){
					u[x]=u[x]+c[y];
					H=H+c[y];
				}
				else{
					u[x]=u[x]-c[y];
					H=H-c[y];
				}
			}
			MOD(u[x]);
			MOD(H);
		}
		if(op==2){
			cin>>x;
			H=H-u[x]+t[x];
			u[x]=t[x];
			p[x]=0;
			h[x].clear();
			if(fa[x]!=0){
				if(p[fa[x]]&&h[fa[x]].find(x)!=h[fa[x]].end()){
					u[fa[x]]=u[fa[x]]-c[x];
					H=H-c[x];
					h[fa[x]].erase(x);
				}
				if(!p[fa[x]]&&h[fa[x]].find(x)==h[fa[x]].end()){
					u[fa[x]]=u[fa[x]]-c[x];
					H=H-c[x];
					h[fa[x]].insert(x);
				}
				MOD(u[fa[x]]);
			}
			MOD(H);
		}
		if(op==3){
			cin>>x;
			H=H-u[x];
			u[x]=0;
			p[x]=1;
			h[x].clear();
			if(fa[x]!=0){
				if(p[fa[x]]&&h[fa[x]].find(x)==h[fa[x]].end()){
					u[fa[x]]=u[fa[x]]+c[x];
					H=H+c[x];
					h[fa[x]].insert(x);
				}
				if(!p[fa[x]]&&h[fa[x]].find(x)!=h[fa[x]].end()){
					u[fa[x]]=u[fa[x]]+c[x];
					H=H+c[x];
					h[fa[x]].erase(x);
				}
				MOD(u[fa[x]]);
			}
			MOD(H);
		}
		if(op==4){
			cin>>x;
			H=H-u[x]+t[x]-u[x];
			u[x]=t[x]-u[x];
			MOD(u[x]);
			p[x]=1-p[x];
			if(fa[x]!=0){
				if(p[fa[x]]){
					if(h[fa[x]].find(x)==h[fa[x]].end()){
						H=H+c[x];
						u[fa[x]]=u[fa[x]]+c[x];
						h[fa[x]].insert(x);
					}
					else{
						H=H-c[x];
						u[fa[x]]=u[fa[x]]-c[x];
						h[fa[x]].erase(x);
					}
				}
				else{
					if(h[fa[x]].find(x)==h[fa[x]].end()){
						H=H-c[x];
						u[fa[x]]=u[fa[x]]-c[x];
						h[fa[x]].insert(x);
					}
					else{
						H=H+c[x];
						u[fa[x]]=u[fa[x]]+c[x];
						h[fa[x]].erase(x);
					}
				}
				MOD(u[fa[x]]);
			}
			MOD(H);
		}
		if(op==5){
			cin>>k;
		}
		if(H==f[k])cout<<"YES\n";
		else cout<<"NO\n";
	}
	return 0;
}
```
