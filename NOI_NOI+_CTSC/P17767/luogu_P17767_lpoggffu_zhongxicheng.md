## 前言

自己做的时候发现了次数不到 $8.4\times 10^4$ 的随机化做法，一看题解发现爆标了。遗憾的是自适应交互库能将该做法轻松创飞。没事，反正公告说不自适应，那就乱搞启动。

希望这个题目的做法还是不要那么千篇一律，也希望以后的人不要陷入不会就贺题解的思维定式。

## 做法

次数限制 $10^5$ 整整比 $n$ 多出了 $2\times 10^4$，所以我们的操作次数非常充裕。题目看起来没有好的入手点，那么就为自己创造一个相对好的条件。

比如假如告诉你 $a_1=1,a_2=2$，你显然可以直接通过询问 $(1,i,2)$ 直接算出 $a_i(i\ge 3)$，那就直接做完了。

在排列中通过操作余量找到 $1$ 和 $2$ 的位置是不现实的。然而，该条件稍稍弱化就可以得到一个容易创造的条件。

如果 $a_1$ 和 $a_2$ 都非常小（比方说不超过 $100$，但你不知道这两个数具体是多少），那么你对于所有 $i\ge3$ 都询问一次 $(1,i,2)$，如果 $a_i>200$ 其数值是唯一的，这成功区分开了所有 $200$ 以上的数字。

注意到 $n$ 的位置可以轻易被锁定，因为它的询问值是最大的。由此设 $n$ 的询问值是 $x$，那么 $n-1$ 的询问值必然就是 $x-2$，以此类推，所有满足 $a_i>200$ 的 $a_i$ 就全部被求出了。

之后剩下 $1$ 到 $200$ 的位置未被锁定，但这是简单的。对于所有未确定的位 $i$，设 $p_1,p_2$ 分别表示 $n$ 和 $n-1$ 的位置，询问 $(p_1,i,p_2)$ 即可算出 $a_i$。

现在的问题是，我们怎么找到两个相当小的数？

从原序列中随机抽出 $3$ 个长度为 $1000$ 的不交的下标集合，对于每个集合我们分别用 $1000+O(1)$ 操作找出任意一个极值（不知道靠近 $1$ 还是靠近 $n$），根据鸽巢原理，必然有两个极值在同一边，那么通过 $O(1)$ 次操作完成正确的三选二即可。

由于你可以通过复合随机置换让排列随机，$1000$ 个随机下标中的极值有极大概率不会离某一端距离超过 $500$，所以我们就找到了较小的 $a_1,a_2$，原问题得以解决。

## 代码

```cpp
#define interactive
#include <my/oi.h>

#define vi vector<int>
int query(int,int,int);
vi solve(int n,int sub) {
	if(sub==1 && n==8) {
		static int ori[10][10][10];
		for(int i=1;i<=n;i++)
			for(int j=i+1;j<=n;j++)
				for(int k=j+1;k<=n;k++)
					ori[i][j][k] = query(i,j,k);
		static int a[10];
		iota(a+1,a+1+n,1);
		do {
			bool ok = 1;
			for(int i=1;i<=n;i++) {
				for(int j=i+1;j<=n;j++) {
					for(int k=j+1;k<=n;k++) {
						int tmp = abs(a[i]-a[j])+abs(a[j]-a[k]);
						if(tmp!=ori[i][j][k]) goto die;
					}
				}
			}
			return vi(a+1,a+1+n); die:;
		} while(next_permutation(a+1,a+1+n));
	}
	if(sub==2 && n==8e4) {
		const int N=8e4+5;
		static int p[N];
		iota(p+1,p+1+n,1);
		for(int i=n;i>=1;i--) swap(p[i],p[Rand(1,i)]);
		auto qry=[&](int x,int y,int z) -> int {
			return query(p[x],p[y],p[z]);
		};
		auto most=[&](vi s) -> int {
			switch(_sz(s)) {
				case 1: return s[0];
				case 2: return s[1];
				case 3: {
					int x = s[0], y = s[1], z = s[2];
					int dx = qry(y,x,z);
					int dy = qry(x,y,z);
					int dz = qry(y,z,x);
					int mx = max(max(dx,dy),dz);
					return mx==dx?x:mx==dy?y:z;
				}
				default: {
					int x = s[0], y = s[1], mv = -1e9, val = -1;
					for(int i=2;i<_sz(s);i++) {
						int tmp = qry(x,s[i],y);
						if(tmp>mv) mv = tmp, val = s[i];
					}
					return val;
				}
			}
 		};
		const int K = 1000;
		vi g1,g2,g3;
		for(int i=1;i<=K;i++) g1.pb(i);
		for(int i=1;i<=K;i++) g2.pb(K+i);
		for(int i=1;i<=K;i++) g3.pb(K*2+i);
		int A = most(g1), B = most(g2), C = most(g3);
		int D = most({A,B,C}), m1, m2;
		if(D==A) m1=B,m2=C;
		if(D==B) m1=A,m2=C;
		if(D==C) m1=A,m2=B;
		static int val[N],ans[N];
		for(int i=1;i<=n;i++) if(i!=m1 && i!=m2) val[i] = qry(m1,i,m2);
		int far = *max_element(val+1,val+1+n);
		for(int i=1,tmp;i<=n;i++) {
			tmp = n-(far-val[i])/2;
			if(tmp>1000) ans[i] = tmp;
		}
		int p1 = find(ans+1,ans+1+n,n)-ans;
		int p2 = find(ans+1,ans+1+n,n-1)-ans;
		for(int i=1;i<=n;i++) {
			if(!ans[i]) {
				int cur = qry(p1,i,p2);
				ans[i] = (n*2-1-cur)/2;
			}
		}
		static int ori[N];
		for(int i=1;i<=n;i++) ori[p[i]]=ans[i];
		return vi(ori+1,ori+1+n);
	}
}
```
