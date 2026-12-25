目前题解区有两种做法，一种是 Kruskal 重构树，一种是整体二分。在这里提供第三种做法：~~可持久化~~支持访问历史版本的并查集。


---
首先，我们注意到每次一定会跳到能跳到的山峰中最高的那一座。假设我们能够从 $a$ 跳到 $b$，从 $b$ 能跳到 $c$，那么我们从 $a$ 跳到能跳到的最高的山峰之后，下一步跳跃可以返回 $a$ 然后到 $b$ 然后到 $c$。因此跳到能跳到的山峰中最高的那一座是严格不劣的。

那么考虑这个过程，我们先将山峰从小到大排序处理，然后维护一个并查集，每次我们合并所有两座山峰高度均小于当前山峰高度加上 $L$ 的相邻的山峰对，然后当前山峰所在的集合就是能一步跳到的山峰的集合。我们再维护每个集合最高的山峰，就可以知道从每座山峰出发，下一步要跳到哪座山峰。

对于查询，显然从起点开始每次我们跳到下一座山峰直到这座山峰能一步调到终点，这个过程中的跳跃数就是答案。由于我们已经知道下一座山峰是什么，因此可以考虑倍增；对于判断某座山峰能否一步跳到终点，~~我们考虑可持久化并查集~~我们发现，可持久化并查集加上倍增是 $O(n\log^3 n)$ 的，[很难卡过去](https://www.luogu.com.cn/record/233742737)。注意到我们并不需要修改历史版本，只需要查询历史版本；因此我们其实不需要可持久化。注意到如果不使用路径压缩的话，每个 $fa$ 只会被改变一次；因此我们在改变 $fa$ 时可以存下每个 $fa$ 是在哪个历史版本被改变的，这个历史版本之前实际的 $fa_i=i$。然后复杂度就变成了 $O(n\log^2 n)$，跑起来很轻松。

注：这种并查集不知道为什么 OI WIKI 上没有，网上也很难搜到。最后还是 deepseek 找到的。

代码：

```cpp
#include<iostream>
#include<algorithm>
#include<vector>
#include<cstring>
using namespace std;
#define maxn 300005
#define mid ((l+r)>>1)
struct edge{
	int u,v,w;
	edge(){}
	edge(int uu,int vv,int ww){
		u=uu;
		v=vv;
		w=ww;
	}
	bool operator<(const edge rhs)const{
		return w<rhs.w;
	}
}e[maxn<<1];
int fa[maxn],dep[maxn],ed[maxn],tote,h,w,_l,t[maxn],nxt[maxn][21],cnte[maxn],q;
pair<int,int> node[maxn],maxt[maxn];
inline int get(int x,int _ed){
	if(_ed<ed[x]){
		return x;
	}
	return get(fa[x],_ed);
}
inline void merge(int x,int y){
	x=get(x,tote);
	y=get(y,tote);
	if(x==y){
		return;
	}
	if(dep[x]>dep[y]){
		swap(x,y);
	}
	fa[x]=y;
	ed[x]=++tote;
	dep[y]=max(dep[y],dep[x]+1);
	maxt[y]=max(maxt[x],maxt[y]);
	return;
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cin>>h>>w>>_l;
	for(register int i=1;i<=h;i++){
		for(register int j=1;j<=w;j++){
			cin>>t[(i-1)*w+j];
			node[(i-1)*w+j]=make_pair(t[(i-1)*w+j],(i-1)*w+j);
		}
	}
	int tot=0,cnt=1;
	for(register int i=1;i<=h;i++){
		for(register int j=1;j<=w;j++){
			if(j!=w){
				e[++tot]=edge((i-1)*w+j,(i-1)*w+j+1,max(t[(i-1)*w+j],t[(i-1)*w+j+1]));
			}
			if(i!=h){
				e[++tot]=edge((i-1)*w+j,i*w+j,max(t[(i-1)*w+j],t[i*w+j]));
			}
		}
	}
	sort(node+1,node+h*w+1);
	sort(e+1,e+tot+1);
	for(int i=1;i<=h*w;i++){
		fa[i]=i;
		maxt[i]=make_pair(t[i],i);
	}
	memset(ed,0x3f,sizeof(ed));
	for(register int i=1;i<=h*w;i++){
		while(cnt<=tot&&e[cnt].w<=node[i].first+_l){
			merge(e[cnt].u,e[cnt].v);
			cnt++;
		}
		cnte[node[i].second]=tote;
		nxt[node[i].second][0]=maxt[get(node[i].second,tote)].second;
	}
	for(register int i=1;i<20;i++){
		for(register int j=1;j<=h*w;j++){
			nxt[j][i]=nxt[nxt[j][i-1]][i-1];
		}
	}
	cin>>q;
	while(q--){
		int a,b,c,d,k=19,ans=0;
		cin>>a>>b>>c>>d;
		a=(a-1)*w+b;
		c=(c-1)*w+d;
		if(get(a,cnte[nxt[a][19]])!=get(c,cnte[nxt[a][19]])){
			cout<<"-1\n";
			continue;
		}
		if(get(a,cnte[a])==get(c,cnte[a])){
			cout<<"1\n";
			continue;
		}
		while(~k){
			if(get(a,cnte[nxt[a][k]])!=get(c,cnte[nxt[a][k]])){
				a=nxt[a][k];
				ans+=(1<<k);
			}
			k--;
		}
		cout<<ans+2<<'\n';
	}
	return 0;
}
```
