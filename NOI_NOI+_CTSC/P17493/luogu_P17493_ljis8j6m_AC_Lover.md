原来的排列没有什么性质，不妨考虑进行第一次操作后的序列。

我们发现序列会分成两个分别递增的序列，手玩一下，之后的操作就是把一部分切出来归并到另一边。不妨在值域上考虑这个问题，令 $c_x$ 表示数 $x$ 隶属左半边还是右半边转成 $01$ 序列。不难发现序列可以被刻画成 $000\dots 0[1\dots 0]111\dots 1$，如果中间部分没掉了，也就是所有 $1$ 都在 $0$ 之后时原序列就有序了。考虑此时一次操作带来的影响：

![](https://cdn.luogu.com.cn/upload/image_hosting/4zpa865s.webp)

如果操作在左半区间，对应在值域上就是把最后的几个 $0$ 变成 $1$。

同理，如果操作在右半区间，对应在值域上就是把最后的几个 $1$ 变成 $0$。

由此发现单调性，操作的本质就是 $01$ 往里缩的过程，因此可以用 dp 解决，在值域上令 $f_{l,r}$ 表示第一个 $1$ 的位置在 $l$，最后一个 $0$ 的位置在 $r$ 时，序列有序的期望操作次数。

转移就是枚举是 $0$ 缩还是 $1$ 缩，缩掉几个：

$$
f_{l,r}=\frac{1}{n}\left(\sum_{k=l}^{r-1} [c_k=0]f_{l,k}+\sum_{k=l+1}^r[c_k=1]f_{k,r}+f_{l,r}\right) \\
\Rightarrow f_{l,r}=\frac{1}{n-1}\left(\sum_{k=l}^{r-1} [c_k=0]f_{l,k}+\sum_{k=l+1}^r[c_k=1]f_{k,r}+n\right)
$$

直接前缀和优化即可。时间复杂度 $O(n^3)$。

:::success[代码]
```cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long ll;
const int mod=998244353;
inline int Mod(int x) { return x<0 ? x+mod : (x>=mod ? x-mod : x); }
inline void adm(int &x,int y) { x=Mod(x+y); }
inline int qmi(ll a,int b) { ll res=1; for (;b;b>>=1,a=a*a%mod) if (b&1) res=res*a%mod; return res; }
const int N=505;
int n,inv; int per[N], p[N];
int col[N]; int f[N][N], suml[N], sumr[N];
int mn[N][N];

int work()
{
	for (int l=1;l<=n;l++) for (int r=l-1;r<=n;r++) f[l][r]=0, mn[l][r]=n+1;
	for (int i=n,lst=n+1;i;i--) col[i] ? (mn[i][i]=lst) : (lst=i);
	for (int l=1;l<=n;l++) for (int r=l;r<=n;r++) mn[l][r]=min(mn[l][r-1],mn[r][r]);
	for (int i=1;i<=n;i++) suml[i]=sumr[i]=0;
	for (int len=1;len<=n;len++) 
	{
		for (int l=1;l+len-1<=n;l++)
		{
			int r=l+len-1; 
			if (mn[l][r]>r || col[l]!=1 || col[r]!=0) continue;
			f[l][r]=((ll)suml[l]+sumr[r]+n)*inv%mod;
			adm(suml[l],f[l][r]), adm(sumr[r],f[l][r]);
		}
	}
	int l=1; while (l<=n && !col[l]) l++;
	int r=n; while (r>=1 && col[r]) r--;
	return f[l][r];
}

void solve()
{
	cin >> n; inv=qmi(n-1,mod-2); int ans=0; bool incr=true;
	for (int i=1;i<=n;i++) cin >> per[i], incr&=(per[i]>per[i-1]);
	if (incr) { cout << "0\n"; return; }
	for (int k=1;k<=n;k++)
	{
		for (int i=1;i<=n;i++) p[i]=per[i];
		sort(p+1,p+k+1), sort(p+k+1,p+n+1);
		for (int i=1;i<=k;i++) col[p[i]]=0;
		for (int i=k+1;i<=n;i++) col[p[i]]=1;
		adm(ans,work());
	}
	ans=Mod(1+1ll*ans*qmi(n,mod-2)%mod);
	cout << ans << "\n";
}

int main()
{
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	int T; cin >> T;
	while (T--) solve();
	return 0;
}
```
:::
