## 「JOISC 2014 Day1」历史研究



### 题意：

- IOI 国历史研究的大牛——JOI 教授，最近获得了一份被认为是古代 IOI 国的住民写下的日记。JOI 教授为了通过这份日记来研究古代 IOI 国的生活，开始着手调查日记中记载的事件。
  日记中记录了连续 $n$ 天发生的事件，每天发生一件事件。
  事件有种类之分。第 $i$ 天发生的事件的种类用一个整数 $x_i$ 表示，$x_i$ 越大，事件的规模就越大。
  JOI 教授决定用如下的方法分析这些日记：

  1. 选择日记中连续的一些天作为分析的时间段；
  2. 事件种类 $t$ 的重要度为 $t$ 与这段时间内重要度为 $t$ 的事件数的乘积；
  3. 计算出所有事件种类的重要度，输出其中的最大值。

  请制作一个帮助教授分析的程序，每次给出分析的区间，你需要输出重要度的最大值。



### 解法：

- 求区间数值 $\times$ 出现次数的最大值。

  如果直接莫队，需要带 $\log$ 的数据结构支持 $l$ 增加或 $r$ 减小的改变，这是不行的。

  只让 $l$ 减或 $r$ 增，用回滚莫队即可。



### 代码：

```cpp
#include<bits/stdc++.h>
//#include<ext/pb_ds/assoc_container.hpp>
#define pii pair<int,int>
#define fi first
#define se second
#define MP make_pair
//#define int long long
#define rep(i,j,k) for(int i=(j);i<=(k);i++)
#define per(i,j,k) for(int i=(j);i>=(k);i--)
#define SZ(v) (int)v.size()
#define ALL(v) v.begin(),v.end()
#define eb emplace_back
#define ep emplace
#define FIO(x) freopen(#x".in","r",stdin);freopen(#x".out","w",stdout);
typedef long long ll;
typedef unsigned long long ull;
typedef double db;
typedef long double ldb;
//typedef __int128 lll;
//typedef unsigned __int128 ulll;
using namespace std;
//using namespace __gnu_pbds;
bool Mbe;

//char buf[1<<20],*p1,*p2;
//#define getchar() (p1 == p2 && (p2 = (p1 = buf) + fread(buf,1,1<<20,stdin), p1 == p2) ? 0 : *p1++)
int read(){
	int s=0,f=1;
	char c=getchar();
	while(c<'0'||c>'9')f^=(c=='-'),c=getchar();
	while(c>='0'&&c<='9')s=s*10+c-'0',c=getchar();
	return f?s:-s;
}
template<typename T>void chkmin(T&x,T y){if(y<x)x=y;}
template<typename T>void chkmax(T&x,T y){if(y>x)x=y;}
//int fplus(int x,int y){return x+y>=mod?x+y-mod:x+y;}
//void Fplus(int&x,int y){x=fplus(x,y);}
//int fminus(int x,int y){return x-y<0?x+mod-y:x-y;}
//void Fminus(int&x,int y){x=fminus(x,y);}
//int fpow(int x,int k=mod-2){
//	int res=1;
//	for(;k;k>>=1){
//		if(k&1)res=(ll)res*x%mod;
//		x=(ll)x*x%mod;
//	}
//	return res;
//}

const int N=100005,B=300;
int n,Q,a[N],buc[N],bel[N],lsh[N],top;
ll ans[N];
struct Query{
	int l,r,id;
}q[N];
vector<pair<pii,int>>qry[N];

bool Med;
signed main(){
	fprintf(stderr,"%.3lfMb\n",(&Mbe-&Med)/1024./1024.);
	n=read(),Q=read();
	rep(i,1,n)a[i]=lsh[i]=read();
	sort(lsh+1,lsh+n+1);
	top=unique(lsh+1,lsh+n+1)-lsh-1;
	rep(i,1,n)a[i]=lower_bound(lsh+1,lsh+top+1,a[i])-lsh;
	rep(i,1,n)bel[i]=(i-1)/B+1;
	rep(i,1,Q){
		int l=read(),r=read();
		if(bel[l]==bel[r]){
			rep(j,l,r)chkmax(ans[i],(ll)lsh[a[j]]*++buc[a[j]]);
			rep(j,l,r)buc[a[j]]--;
		}else{
			qry[bel[l]+1].eb(MP(l,r),i);
		}
	}
	rep(i,1,bel[n])if(!qry[i].empty()){
		memset(buc,0,sizeof buc);
		sort(ALL(qry[i]),[](auto&x,auto&y){return x.fi.se<y.fi.se;});
		int cur=(i-1)*B+1;
		ll now=0;
		for(auto&it:qry[i]){
			int l=it.fi.fi,r=it.fi.se,id=it.se;
			while(cur<=r)chkmax(now,(ll)lsh[a[cur]]*++buc[a[cur]]),cur++;
			ans[id]=now;
			per(j,(i-1)*B,l)chkmax(ans[id],(ll)lsh[a[j]]*++buc[a[j]]);
			per(j,(i-1)*B,l)buc[a[j]]--;
		}
	}
	rep(i,1,Q)printf("%lld\n",ans[i]);
	return 0;
}
```
