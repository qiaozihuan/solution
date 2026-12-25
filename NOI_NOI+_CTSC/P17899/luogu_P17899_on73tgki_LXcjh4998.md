这 $\varphi(ab)$ 也太难处理了，考虑 $\varphi(ab)=\frac{\varphi(a)\varphi(b)(a,b)}{\varphi((a,b))}$。

考虑枚举 $g=(a,b)$。

由于 $\frac{g}{\varphi(g)}=\frac{gk}{\varphi(g)k}\le\frac{gk}{\varphi(gk)}$，因此我们直接最大化 $\varphi(a)\varphi(b)$ 就是对的，不会使答案偏大或者偏小。

由支配对容易得到，每个数找到左和右第一个值大于它的位置，即可保证二维数点的正确性。

枚举 $g$，把是 $g$ 的倍数的位置拉出来跑单调栈即可。

同时注意到 $\frac{g}{\varphi(g)}$ 只和 $g$ 的质因子集合有关，因此只需枚举 $\mu(g)\neq 0$ 的 $g$。

因此这题就变成了 $O(\sum_{i=1}^n|\mu(i)|\frac{n}{i})$ 个点，$q$ 次查询的二维数点问题。

按照左端点扫描线，树状数组维护前缀最大值即可。

::::success[code [record](https://www.luogu.com.cn/record/310953230)]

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
using float64=double;using float80=long double;constexpr int INF=0x3f3f3f3f,MINF=0xcfcfcfcf;constexpr int64 INF64=0x3f3f3f3f3f3f3f3f,MINF64=0xcfcfcfcfcfcfcfcf;constexpr float64 INFDB=1e50,eps=1e-9,PHI=0.618033988749894848204586834,PI=3.1415926535897932;
template<class _Tp>inline void chkMax(_Tp &x,const _Tp &y){x<y?x=y:x;}template<class _Tp>inline void chkMin(_Tp &x,const _Tp &y){y<x?x=y:x;}
inline int addMod(const int &x,const int &y,const int mod){int ans=x+y;return ans>=mod?ans-mod:ans;}inline int subMod(const int &x,const int &y,const int mod){int ans=x-y;return ans<0?ans+mod:ans;}inline int mulMod(const int &x,const int &y,const int mod){return 1ll*x*y%mod;}
constexpr int N=5e5+10,M=2*4382157+10;int __test_num=1,__task_id,__tst;using namespace std;void __init();

int n,q,A[N],rk[N],pre[N],l[N],r[N];int64 ans[N];
int pcnt,P[N],phi[N],mu[N];bool np[N];int64 c[N];
int m,buc[N],tp,stk[N],TOT,PRE[N],L[M],R[M],BUC[M];int64 VAL[M];

bool __med;void __solve(int __test_id){
	cin>>n;
	forUp(i,1,n)cin>>A[i],rk[A[i]]=i;
	mu[1]=phi[1]=1;forUp(i,2,n){
		if(!np[i])phi[i]=(P[++pcnt]=i)+(mu[i]=-1);
		for(int j=1,x;j<=pcnt&&(x=i*P[j])<=n;++j){
			np[x]=true;
			if(i%P[j]==0){
				phi[x]=phi[i]*P[j];
				break;
			}
			phi[x]=phi[i]*phi[P[j]];
			mu[x]=-mu[i];
		}
	}
	forUp(g,1,n)if(mu[g]){
		m=0;for(int v=g;v<=n;v+=g)buc[++m]=rk[v];
		auto add=[&](int l,int r){
			++TOT,L[TOT]=l,R[TOT]=r;
			VAL[TOT]=1ll*phi[A[l]]*phi[A[r]]/phi[g]*g;
		};
		sort(buc+1,buc+m+1);tp=0;forUp(i,1,m){
			while(tp&&phi[A[stk[tp]]]<phi[A[buc[i]]])add(stk[tp--],buc[i]);
			if(tp)add(stk[tp],buc[i]);stk[++tp]=buc[i];
		}
	}
	forUp(i,1,TOT)++PRE[L[i]];
	forDown(i,n,0)PRE[i]+=PRE[i+1];
	forDown(i,TOT,1)BUC[--PRE[L[i]]]=i;
	cin>>q;
	forUp(i,1,q)cin>>l[i]>>r[i];
	forUp(i,1,q)++pre[l[i]];
	forDown(i,n,0)pre[i]+=pre[i+1];
	forDown(i,q,1)buc[--pre[l[i]]]=i;
	forDown(i,n,1){
		forUP(k,PRE[i],PRE[i-1]){
			int p=R[BUC[k]];int64 v=VAL[BUC[k]];
			for(;p<=n;p+=p&-p)chkMax(c[p],v);
		}
		forUP(k,pre[i],pre[i-1]){
			int p=r[buc[k]];int64 &res=ans[buc[k]];
			for(;p;p&=p-1)chkMax(res,c[p]);
		}
	}
	forUp(i,1,q)cout<<ans[i]<<'\n';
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
	//cin>>__task_id;
	//cin>>__test_num;
}
```

::::
