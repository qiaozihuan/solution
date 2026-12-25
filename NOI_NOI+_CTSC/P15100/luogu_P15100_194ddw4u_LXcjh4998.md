考虑用线段树维护一个区间的最小值，记为 $val$。

可以在每个结点维护一个 ```multiset```，表示这个结点所代表的区间，有哪些完全覆盖这个区间的高度。

```pushup``` 就是先计算左右儿子 $val$ 的 $\min$，再与 ```multiset``` 中的最大值取 $\max$。

查询是与 ```pushup``` 类似的道理。

修改就是定位到一个区间后，将对应的高度从 ```multiset``` 中插入或删除，并更新 $val$。

其实就是标记永久化吧。

代码很好写，注意需要先将 $r\leftarrow r-1$，离散化时把 $pos-1,pos,pos+1$ 都进行离散化。

::::info[code]
```cpp
#include<bits/stdc++.h>
#define forUp(i,a,b) for(int i=(a);i<=(b);++i)
#define forUP(i,a,b) for(int i=(a);i<(b);++i)
#define forDown(i,a,b) for(int i=(a);i>=(b);--i)
#define forG(u,v) for(int __i=head[u],v=to[__i];__i;__i=nxt[__i],v=to[__i])
#define forWG(u,v,c) for(int __i=head[u],v=to[__i],c=w[__i];__i;__i=nxt[__i],v=to[__i],c=w[__i])
#define pushb push_back
#define popb pop_back
#define pushf push_front
#define popf pop_front
#define popc __builtin_popcount
#define popc64 __builtin_popcountll
#define seteps(n) fixed<<setprecision(n)
bool __mst;using uint=unsigned int;using int64=long long;using uint64=unsigned long long;using int128=__int128;using uint128=unsigned __int128;using float64=double;using float80=long double;
constexpr int INF=0x3f3f3f3f,MINF=0xcfcfcfcf;constexpr int64 INF64=0x3f3f3f3f3f3f3f3f,MINF64=0xcfcfcfcfcfcfcfcf;constexpr float64 INFDB=1e50,eps=1e-6;
template<class _Tp>inline void chkMax(_Tp &x,const _Tp &y){if(x<y)x=y;}template<class _Tp>inline void chkMin(_Tp &x,const _Tp &y){if(x>y)x=y;}
inline int addMod(const int &x,const int &y,const int mod){int ans=x+y;return ans>=mod?ans-mod:ans;}inline int subMod(const int &x,const int &y,const int mod){int ans=x-y;return ans<0?ans+mod:ans;}
constexpr int N=2e5+10,M=N*6;int __test_num=1,__task_id,__tst;using namespace std;void __init();

int q,op[N],tot,id[N],l[N],r[N],h[N],V,lsh[M];
int getlsh(int val){return lower_bound(lsh+1,lsh+V+1,val)-lsh;}

int val[M<<2];multiset<int> tag[M<<2];
void pushup(int rt,int l,int r){
	val[rt]=*--tag[rt].end();
	if(l<r)val[rt]=max(val[rt],min(val[rt<<1],val[rt<<1|1]));
}
void build(int rt,int l,int r){
	tag[rt].insert(0);val[rt]=0;
	if(l==r)return;
	int mid=l+r>>1;
	build(rt<<1,l,mid);build(rt<<1|1,mid+1,r);
}
void update(int rt,int l,int r,int L,int R,int h,int opt){
	if(L<=l&&r<=R){
		if(opt==1)tag[rt].insert(h);
		else tag[rt].erase(tag[rt].find(h));
		pushup(rt,l,r);
		return;
	}
	int mid=l+r>>1;
	if(L<=mid)update(rt<<1,l,mid,L,R,h,opt);
	if(mid<R)update(rt<<1|1,mid+1,r,L,R,h,opt);
	pushup(rt,l,r);
}
int query(int rt,int l,int r,int L,int R){
	if(L<=l&&r<=R)return val[rt];
	int mid=l+r>>1,ans=INF;
	if(L<=mid)chkMin(ans,query(rt<<1,l,mid,L,R));
	if(mid<R)chkMin(ans,query(rt<<1|1,mid+1,r,L,R));
	chkMax(ans,*--tag[rt].end());
	return ans;
}

bool __med;void __solve(int __test_id){
	cin>>q;
	forUp(i,1,q){
		char c;cin>>c;
		if(c=='+'){
			op[i]=1;
			cin>>l[i]>>r[i]>>h[i];--r[i];
			lsh[++V]=l[i]-1,lsh[++V]=r[i]-1;
			lsh[++V]=l[i],lsh[++V]=r[i];
			lsh[++V]=l[i]+1,lsh[++V]=r[i]+1;
			id[++tot]=i;
		}
		if(c=='-'){
			op[i]=2;int lst;cin>>lst;lst=id[lst];
			l[i]=l[lst],r[i]=r[lst],h[i]=h[lst];
		}
		if(c=='?'){
			op[i]=3;
			cin>>l[i]>>r[i];--r[i];
			lsh[++V]=l[i]-1,lsh[++V]=r[i]-1;
			lsh[++V]=l[i],lsh[++V]=r[i];
			lsh[++V]=l[i]+1,lsh[++V]=r[i]+1;
		}
	}
	sort(lsh+1,lsh+V+1);V=unique(lsh+1,lsh+V+1)-lsh-1;
	build(1,1,V);
	forUp(i,1,q){
		if(op[i]==1)update(1,1,V,getlsh(l[i]),getlsh(r[i]),h[i],1);
		if(op[i]==2)update(1,1,V,getlsh(l[i]),getlsh(r[i]),h[i],-1);
		if(op[i]==3)cout<<query(1,1,V,getlsh(l[i]),getlsh(r[i]))<<'\n';
	}
}
signed main(){
	__init();
	forUp(i,1,__test_num)__solve(i);
	cerr<<1000.0*(clock()-__tst)/CLOCKS_PER_SEC<<"ms "<<((&__mst)-(&__med))/1024.0/1024.0<<"MB"<<'\n';
	return 0;
}
void __init(){
	__tst=clock();
	#ifndef use_file
	//#define use_file
	#endif
	#ifdef use_file
	const string __file_name="test";freopen((__file_name+".in").c_str(),"r",stdin);freopen((__file_name+".out").c_str(),"w",stdout);
	#endif
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	//scanf("%d",&__test_num);
	//cin>>__test_num;
}
```
::::
