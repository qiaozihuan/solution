相当于维护两个维度上的最小值和最大值。

绕非原点旋转，相当于先平移，再绕原点旋转，再平移。

线段树容易单独维护平移和旋转标记。

考虑下放时先旋转再平移，则打旋转标记时顺便维护平移标记即可。

代码中旋转标记对于坐标的影响是对于三种分别维护的，也可以变成转几次 $90$ 度的维护。

::::success[code [record](https://www.luogu.com.cn/record/311979785)]

```cpp
#include<bits/stdc++.h>
//#include<atcoder/all>
#define forUp(i,a,b) for(int i=(a);i<=(b);++i)
#define forUP(i,a,b) for(int i=(a);i<(b);++i)
#define forDown(i,a,b) for(int i=(a);i>=(b);--i)
#define pushb push_back
#define popb pop_back
#define pushf push_front
#define popf pop_front
#define popc __builtin_popcount
#define popc64 __builtin_popcountll
#define seteps(n) fixed<<setprecision(n)
bool __mst;using int16=short;using uint16=unsigned short;using uint=unsigned int;using int64=long long;using uint64=unsigned long long;using int128=__int128;using uint128=unsigned __int128;
using float64=double;using float80=long double;constexpr int INF=0x3f3f3f3f,MINF=0xcfcfcfcf;constexpr int64 INF64=0x3f3f3f3f3f3f3f3f,MINF64=0xcfcfcfcfcfcfcfcf;constexpr float64 INFDB=1e50,eps=1e-10,PHI=0.618033988749894848204586834,PI=3.1415926535897932;
template<class _Tp>inline void chkMax(_Tp &x,const _Tp &y){x<y?x=y:x;}template<class _Tp>inline void chkMin(_Tp &x,const _Tp &y){y<x?x=y:x;}
inline int addMod(const int &x,const int &y,const int mod){int ans=x+y;return ans>=mod?ans-mod:ans;}inline int subMod(const int &x,const int &y,const int mod){int ans=x-y;return ans<0?ans+mod:ans;}inline int mulMod(const int &x,const int &y,const int mod){return 1ll*x*y%mod;}
constexpr int N=2e5+10,M=N<<2;int __test_num=1,__task_id,__test_id=1,__tst;using namespace std;void __init();

int n,q,x[N],y[N];
int rot[M];int64 xmn[M],xmx[M],ymn[M],ymx[M],mvx[M],mvy[M];bool leaf[M];
void pushup(int rt){
	xmn[rt]=min(xmn[rt<<1],xmn[rt<<1|1]);
	xmx[rt]=max(xmx[rt<<1],xmx[rt<<1|1]);
	ymn[rt]=min(ymn[rt<<1],ymn[rt<<1|1]);
	ymx[rt]=max(ymx[rt<<1],ymx[rt<<1|1]);
}
void modifyrot(int rt,int tag){
	rot[rt]=(rot[rt]+tag)&3;
	if(tag==1){
		swap(xmn[rt],ymn[rt]);swap(xmx[rt],ymx[rt]);
		swap(ymn[rt],ymx[rt]);ymn[rt]=-ymn[rt];ymx[rt]=-ymx[rt];
		swap(mvx[rt],mvy[rt]);mvy[rt]=-mvy[rt];
	}
	if(tag==2){
		swap(xmn[rt],xmx[rt]);xmn[rt]=-xmn[rt];xmx[rt]=-xmx[rt];
		swap(ymn[rt],ymx[rt]);ymn[rt]=-ymn[rt];ymx[rt]=-ymx[rt];
		mvx[rt]=-mvx[rt];mvy[rt]=-mvy[rt];
	}
	if(tag==3){
		swap(xmn[rt],ymn[rt]);swap(xmx[rt],ymx[rt]);
		swap(xmn[rt],xmx[rt]);xmn[rt]=-xmn[rt];xmx[rt]=-xmx[rt];
		swap(mvx[rt],mvy[rt]);mvx[rt]=-mvx[rt];
	}
}
void modifymov(int rt,int64 tagx,int64 tagy){
	mvx[rt]+=tagx;xmn[rt]+=tagx;xmx[rt]+=tagx;
	mvy[rt]+=tagy;ymn[rt]+=tagy;ymx[rt]+=tagy;
}
void pushdown(int rt){
	if(rot[rt]){
		modifyrot(rt<<1,rot[rt]);
		modifyrot(rt<<1|1,rot[rt]);
		rot[rt]=0;
	}
	if(mvx[rt]||mvy[rt]){
		modifymov(rt<<1,mvx[rt],mvy[rt]);
		modifymov(rt<<1|1,mvx[rt],mvy[rt]);
		mvx[rt]=mvy[rt]=0;
	}
}
void build(int rt,int l,int r){
	if(l==r){
		xmn[rt]=xmx[rt]=x[l];
		ymn[rt]=ymx[rt]=y[l];
		leaf[rt]=true;return;
	}
	int mid=l+r>>1;build(rt<<1,l,mid);
	build(rt<<1|1,mid+1,r);pushup(rt);
}
void updaterot(int rt,int l,int r,int L,int R,int tag){
	if(L<=l&&r<=R)return modifyrot(rt,tag);
	int mid=l+r>>1;pushdown(rt);
	if(L<=mid)updaterot(rt<<1,l,mid,L,R,tag);
	if(mid<R)updaterot(rt<<1|1,mid+1,r,L,R,tag);
	pushup(rt);
}
void updatemov(int rt,int l,int r,int L,int R,int64 tagx,int64 tagy){
	if(L<=l&&r<=R)return modifymov(rt,tagx,tagy);
	int mid=l+r>>1;pushdown(rt);
	if(L<=mid)updatemov(rt<<1,l,mid,L,R,tagx,tagy);
	if(mid<R)updatemov(rt<<1|1,mid+1,r,L,R,tagx,tagy);
	pushup(rt);
}

bool __med;void __solve(){
	cin>>n>>q;forUp(i,1,n)cin>>x[i]>>y[i];
	build(1,1,n);while(q--){
		int l,r,x,y,a;cin>>l>>r>>x>>y>>a;a/=90;
		updatemov(1,1,n,l,r,-x,-y);
		updaterot(1,1,n,l,r,a);
		updatemov(1,1,n,l,r,x,y);
		cout<<(xmx[1]-xmn[1])*(ymx[1]-ymn[1])<<'\n';
	}
}
signed main(){
	__init();
	for(;__test_id<=__test_num;++__test_id)__solve();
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
	//cin>>__task_id;
	//cin>>__test_num;
}
```

::::
