啥神人题目名能过审。

考虑按 $b$ 排序。由于数据随机，所以排序后后缀 $c$ 能使线性基满的数只会到 $O(m)$ 个。对于这些后缀未能使线性基满的，对这些进行暴力；其他的由于肯定能使线性基满，跟 $a_ib_i(2^m-1)$ 取最大值即可。

总复杂度应该是 $O(n\log n+m^3)$ 的。

代码（使用了基数排序）：

```cpp
#include<bits/stdc++.h>
using namespace std;
//省略快读
#define ull uint64_t
constexpr int N=5e6+5;
ull x;unsigned __int128 ans;int n,m;
struct node{ull a,b,c;}p[N],q[N];
unsigned bucket[65536];
#define work(FR,TO,LEN,BIT){\
	memset(bucket,0,sizeof(bucket));\
	for(node*it=(FR)+LEN;it!=(FR);it--)++bucket[(it[-1].b>>BIT)&65535];\
	for(unsigned*it=bucket;it!=bucket+65535;it++)it[1]+=it[0];\
	for(node*it=(FR)+LEN;it!=(FR);it--)(TO)[--bucket[(it[-1].b>>BIT)&65535]]=it[-1];\
}
struct Linear_basis{
	ull a[64];int cnt;
	inline void insert(ull x){
		for(int i=m;~i;--i)
			if((x>>i)&1){
				if(!a[i]){a[i]=x,++cnt;return;}
				else x^=a[i];
			}
	}inline ull qmax(ull x){
		ull res=x;
		for(int i=m;~i;--i)if((res^a[i])>res)res=res^a[i];
		return res;
	}inline void clear(){cnt=0,__builtin_memset(a,0,sizeof(a));}
}l;
#define shift(x) (x^=x<<13,x^=x>>17,x^=x<<5,x)
signed main(){
	cin>>n>>m>>x;++x;const ull mod=(1ull<<m)-1;
    for(int i=1;i<=n;++i)q[i].a=shift(x)&mod;
    for(int i=1;i<=n;++i)q[i].b=shift(x)&mod;
	for(int i=1;i<=n;++i)q[i].c=shift(x)&mod;
	work(q+1,p+1,n,0);work(p+1,q+1,n,16);work(q+1,p+1,n,32);
	int fr=n;
	for(;fr>=1;--fr){
		l.clear();
		ans=max(ans,((unsigned __int128)l.qmax(p[fr].c))*p[fr].a*p[fr].b);
		for(int j=fr+1;j<=n;++j){
			l.insert(p[j].c);
			ans=max(ans,((unsigned __int128)l.qmax(p[fr].c))*p[fr].a*p[fr].b);
			if(l.cnt==m)goto S;
		}for(int j=fr-1;j>=1;--j){
			l.insert(p[j].c);
			ans=max(ans,((unsigned __int128)l.qmax(p[fr].c))*p[fr].a*p[j].b);
			if(l.cnt==m)break;
		}
	}S:for(;fr>=1;--fr)ans=max(ans,((unsigned __int128)mod)*p[fr].a*p[fr].b);
	//省略输出 
	return 0;
}
```
