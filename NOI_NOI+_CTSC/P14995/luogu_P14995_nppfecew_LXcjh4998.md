令 $R(n)$ 为半径为 $n$，圆心在原点的圆内整点个数。

感觉这个 $R(n)$ 只能 $O(n)$ 求，所以就不要想着求出所有 $R(n)$ 了。

::::info[$O(n)$ 求 $R(n)$ 的方法]
$$\sum_{r=-n}^n(1+2\left\lfloor\sqrt{n^2-r^2}\right\rfloor)$$
::::

考虑我们真正最需要的是 $R(n)\bmod 8$。

可以证明，$R(n)\equiv1+4n+4\left\lfloor \dfrac{n}{\sqrt{2}}\right\rfloor\pmod8$。

::::info[proof]{open}
考虑一个点 $(x,y)$，若它满足 $x\neq0,y\neq0,|x|\neq |y|$，则可以把以下 $8$ 个点分为一组：
- $(x,y),(x,-y),(-x,y),(-x,-y),(y,x),(y,-x),(-y,x),(-y,-x)$。

而经过简单计算，满足 $x=0$ 或 $y=0$ 或 $|x|=|y|$ 的点的个数为 $1+4n+4\left\lfloor \dfrac{n}{\sqrt{2}}\right\rfloor$。

故 $R(n)\equiv1+4n+4\left\lfloor \dfrac{n}{\sqrt{2}}\right\rfloor\pmod8$。
::::

观察可知，$R(n)\equiv 1,5\pmod 8$，所以考虑按 $R(n)\bmod 8$ 把半径分为两类。

发现每一类至多前 $8$ 小的半径是有用的。  
可以直接暴力枚举两类各选多少个，若满足条件则更新答案。

时间复杂度 $O(n+V)$。

代码很好写。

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
constexpr int N=3e5+10;int __test_num=1,__task_id,__tst;using namespace std;void __init();

int n,all;vector<int> rem1,rem5;
int mod8(int r){return (1+4*r+4*(int)(r/sqrt(2.0)))%8;}

int64 res[N];
int64 R(int r){
	if(res[r])return res[r];
	forUp(i,-r,r)res[r]+=1+2*(int)sqrt(1.0*r*r-1.0*i*i);
	return res[r];
}
int64 pre1[9],pre5[9],ans=INF64;

bool __med;void __solve(int __test_id){
	cin>>n;
	forUp(i,1,n){
		int r;cin>>r;
		if(mod8(r)==1)rem1.pushb(r);
		else rem5.pushb(r);
	}
	sort(rem1.begin(),rem1.end());
	sort(rem5.begin(),rem5.end());
	all=((int)rem1.size()+5*(int)rem5.size())%8;
	int S1=min((int)rem1.size(),8),S5=min((int)rem5.size(),8);
	forUp(i,1,S1)pre1[i]=pre1[i-1]+R(rem1[i-1]);
	forUp(i,1,S5)pre5[i]=pre5[i-1]+R(rem5[i-1]);
	forUp(i,0,S1)forUp(j,0,S5)if((i+j*5)%8==all)chkMin(ans,pre1[i]+pre5[j]);
	cout<<ans<<'\n';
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
