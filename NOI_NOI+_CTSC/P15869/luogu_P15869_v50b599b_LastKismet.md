首先是否存在欧拉回路是好判的，考虑保证重边不相邻出现，你尝试给每个点的所有边两两配对满足配对边邻点不同，只要不存在绝对众数即可。

给配对的边放一组，那么每组的边都形成一个环。你考虑合并一个交点的两个环，设其在两环上的边分别为 $a\ne b,c\ne d$，则 $a\ne c\land b\ne d$ 和 $a\ne d\land b\ne c$ 必然有一个成立，选成立的一种方案直接插入即可，容易用链表维护序列。

```cpp
const int N=1e6+5;

int n,m;
int ecnt,hd[N],ne[N<<1],to[N<<1];
il void adde(int x,int y){
	ne[ecnt]=hd[x];
	to[ecnt]=y;
	hd[x]=ecnt;
	++ecnt;
}

bool vie[N<<1];
int pr[N<<1],dg[N];
int cnt[N];

int dcnt,val[N];

int nx[N],la[N];
void dfs(int x,int fe,int lk){
	int zc=++dcnt;val[zc]=x;
	la[nx[zc]=nx[lk]]=zc,nx[la[zc]=lk]=zc;
	if(!vie[pr[fe^1]]){int e=pr[fe^1];vie[e]=vie[e^1]=1;dfs(to[e],e,zc);}
	int lst=fe^1;
	while(~hd[x])if(!vie[hd[x]]){
		int e=hd[x];hd[x]=ne[hd[x]];
		if(to[e]!=to[lst]&&to[pr[e]]!=to[pr[lst]])vie[e]=vie[e^1]=1,dfs(to[e],e,zc),zc=nx[zc],lst=e;
		else vie[pr[e]]=vie[pr[e]^1]=1,dfs(to[pr[e]],pr[e],zc),zc=nx[zc],lst=pr[e];
	}else hd[x]=ne[hd[x]];
}

void INIT(){}
void MAIN(){
	read(n,m);
	ecnt=0;rep(i,1,n)hd[i]=-1,dg[i]=0;
	rep(i,0,m<<1)vie[i]=0;
	rep(i,1,m){int x,y;read(x,y);adde(x,y),adde(y,x);++dg[x],++dg[y];}
	rep(i,1,n)if(dg[i]&1)return put(-1);
	rep(i,1,n)cnt[i]=0;
	rep(i,1,n){
		vec<pii> v;
		for(int e=hd[i];~e;e=ne[e])v.pub(to[e],e);
		sort(v.begin(),v.end());
		for(auto [y,e]:v)++cnt[y];
		for(auto [y,e]:v)if(cnt[y]>dg[i]/2)return put(-1);
		repl(j,0,dg[i]/2)pr[v[j].sec]=v[j+dg[i]/2].sec,pr[v[j+dg[i]/2].sec]=v[j].sec;
		for(auto [y,e]:v)--cnt[y];
	}
	rep(i,0,ecnt)vie[i]=0;
	nx[0]=la[0]=0;dcnt=0;
	dfs(1,hd[1]^1,0);
	for(int x=nx[0];x;x=nx[x])put(val[x],0);
	put("");
}
```
