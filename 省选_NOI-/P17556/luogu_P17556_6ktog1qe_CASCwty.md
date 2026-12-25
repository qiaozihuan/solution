你说得对，理论上二分哈希只可以拿到 $60$ 分，可是赛时通过大力卡常卡过的，如果数据加强了可能会被崩飞。

## sol

我们记 $k$ 的长度为 $L$，$a_i$ 的长度为 $len_i$。计数的时候很容易想到长度为 $[1,L-1]$ 的串和长度为 $L$ 的串分开算。

对于长度在 $[1,L-1]$ 的字符串，我们记 $cnt_i$ 为长度是 $i$ 的字符串数量（包含 $0$），记 $z_i$ 为长度是 $i$ 的非 $0$ 串数量。那么只需统计 $\sum\limits_{len=1}^{L-1}\sum\limits_{i=1}^{len} z_i \times cnt_i$，特别的 $len=1$ 的时候要算 $0$ 串数量。还是很好算的。

对于长度正好为 $L$ 的串，我们设 $f_i$ 为构成的串前 $i$ 位与 $k$ 一样的情况数量。这就需要用到最长公共前缀了，转移式就是：

$$
f_i=\sum f_{i-len_j}(1 \le i \le L,1 \le j \le n)
$$

同时还需满足 $k$ 的第 $i-len_j+1$ 到 $i$ 位和 $a_j$ 一致。

至于剩下的计数，显然就是 $f_i \times cnt_{L-i}$ 求和了。

这一步理论上需要 $Z$ 函数做或者其他什么的。但是赛时我用毕生所学的神秘优化二分加哈希过了。

:::info[一些神秘优化]
[动物园](https://www.luogu.com.cn/problem/P2375)的一篇题解说在定义二维数组的时候，小的范围放外面会快，这里可以优化。

读入 `string` 直接快读 `getchar` 读入，省掉 `using namespace std` 调用库的时候只调用有用的不写 `#include<bits/stdc++.h>` 这一段。

然后就是一些没必要做的边界直接跳过。

哈希直接自然溢出不写模数，写了很慢。

最长公共前缀求之前先判断第一位一不一样，不一样跳了。
:::

加上神秘优化直接给最慢点推到 $881$ 毫秒，赛时过了（不值得学习）。

:::success[AC code & [record](https://www.luogu.com.cn/record/300243893)]
```cpp
#include<cstring>
#include<cstdio>
#include<iostream>
typedef long long ll;
typedef unsigned long long ull;
int n;
const int N(2e3+5),M(1e4+5),K(1e3+5);
std::string k;
std::string a[N];
const ll mod(998244353);
const int base(131);
ull pw[M];
ull hk[M],h[K][N];
int pre[N][M];
int lenk,len[N];
inline void init(){
	pw[0]=1;
	for(int i(1);i<=M-5;++i) pw[i]=pw[i-1]*base; 
}
inline ull getk(int l,int r){
	return hk[r]-hk[l]*pw[r-l];
}
inline ull get(int i,int l,int r){
	return h[r][i]-h[l][i]*pw[r-l];
}
// solve
int cnt[M],cntnon0[M],cnt0;
int g[M],dp[M];
ll ans;
int l,r,lcp,mid;
ll s;
ull h1,h2;
char c;
int i,d,pos,j;
inline void getstr(std::string &x){
	c=getchar();
	for(;c<'0' || c>'9';) c=getchar();
	for(;c>='0' && c<='9';){
		x+=c;
		c=getchar();
	}
	return ;
}
inline int min(int a,int b){
	return a>b?b:a;
}
inline int max(int a,int b){
	return a>b?a:b;
}
int main(){
	scanf("%d",&n); getstr(k);
	init();
	lenk=k.length();
	for(i=0;i<lenk;++i) hk[i+1]=(hk[i]*base+(k[i]-'0'));
	for(i=1;i<=n;++i){
		getstr(a[i]);
		len[i]=a[i].length();
		for(j=0;j<len[i];++j) h[j+1][i]=(h[j][i]*base+(a[i][j]-'0'));
	} 
	if(k=="0"){
		printf("0\n");
		return 0;
	}
	for(i=1;i<=n;++i){
		++cnt[len[i]];
		if(a[i]!="0"){
			++cntnon0[len[i]];
		}else ++cnt0;
	}
	g[0]=1;
	for(i=1;i<=lenk;++i){
		s=0;
		for(d=1;d<=i;++d){
			if(cnt[d]) s=(s+1LL*cnt[d]*g[i-d]%mod)%mod;
		}g[i]=s;
	}
	for(i=1;i<lenk;++i){
		s=0;
		for(d=1;d<=i;++d){
			if(cntnon0[d]) s=(s+1LL*cntnon0[d]*g[i-d]%mod)%mod; 
		}if(i==1) s=(s+cnt0)%mod;
		ans=(ans+s)%mod; 
	}
	if(lenk==1){
		for(i=1;i<=n;++i){
			if(len[i]==1 && a[i]<k) ans=(ans+1LL)%mod;
		}printf("%lld\n",ans);
		return 0;
	}
	dp[0]=1;
	for(i=1;i<=n;++i){
		for(pos=0;pos<=lenk;++pos){
			if(a[i][0]>k[pos]) continue ;
			if(pos+len[i]>lenk) continue ;
			l=0; r=min(len[i],lenk-pos); lcp=0;
			for(;l<=r;){
				mid=(l+(r-l>>1));
				h1=getk(pos,pos+mid);
				h2=get(i,0,mid);
				if(h1==h2){
					lcp=max(lcp,mid);
					l=mid+1;
				}else r=mid-1;
			}
			if(lcp>=len[i]){
				pre[i][pos]=-1;
			}else{
				if(a[i][lcp]<k[pos+lcp]){
					pre[i][pos]=1;
				}
			}
		}
	}
	for(pos=0;pos<=lenk;++pos){
		if(dp[pos]==0) continue ;
		for(i=1;i<=n;++i){
			if(pos==0 && a[i]=="0") continue ;
			if(pos+len[i]>lenk) continue ;
			if(pre[i][pos]==-1){
				if(pos+len[i]<lenk) dp[pos+len[i]]=(1LL*dp[pos+len[i]]+dp[pos])%mod;
			}else if(pre[i][pos]==1){
				ans=(ans+1LL*dp[pos]*g[lenk-pos-len[i]]%mod)%mod;
			}
		}
	}
	printf("%lld\n",ans);
	return 0;
} 
```
:::
