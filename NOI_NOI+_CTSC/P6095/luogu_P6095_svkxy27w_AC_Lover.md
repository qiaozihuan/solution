后缀数组妙用。

首先注意到数字串中没有 $0$，那么大小的第一关键字就是长度，于是这个最优串的长度一定是 $\ell=\left\lceil\dfrac{n}{K}\right\rceil$，而其他的串要么是 $\ell$ 要么是 $\ell-1$。

看到环，先断环成链复制一份在后面，记这个串为 $S$。由于最大串定长，因此这个串一定是 $T=S[i,i+\ell-1]$ 的形式，考虑怎么求这个串在哪里，注意到这个问题是具有单调性的，即如果串 $S[i,i+\ell-1]$ 作为最大串可以那么 $S[j,j+\ell-1]\ge S[i,i+\ell-1]$ 作为最大串也可以，但是直接二分串是不现实的，考虑对 $S$ 跑后缀排序，求出每个后缀的排名 $rk_i$，那么由于定长，$S[j,j+\ell-1]\ge S[i,i+\ell-1]\Leftrightarrow rk_j\ge rk_i$（其实这个是不严谨的，但是对我们求答案无影响）。于是我们可以转而二分这个 $rk=mid$。

考虑如何判断 $rk_i=mid$ 是否可行，我们相当于要找到一种由 $K$ 个串拼成的分割方案，这个方案的串长 $\ge n$。考虑分割方案中分出的一个以 $x$ 为左端点的串，其长度为 $\ell$ 或 $\ell-1$。若 $rk_x\le rk_i=mid$ 那么说明这个串无论选那个长度都不会大于 $T$，根据贪心我们肯定尽可能让这个串长，即让这个串长度取到 $\ell$，若 $rk_x>rk_i$ 那么这个串如果选长度为 $\ell$ 就爆掉了，所以此时其串长为 $\ell-1$。

那么我们只需要枚举这个分割方案的左端点，然后往右边不断拼上 $K$ 个串，最后判断是否拼到长度 $\ge n$ 即可。但是这样枚举的分割点有 $O(n)$ 个，因此判断复杂度变成了 $O(nK)$，无法接受。考虑优化，我们找一下性质，我们声称只需要枚举左端点 $\le \ell$ 即可。考虑现在 $n=10,\ell=4$，有一种分割方案 $\texttt{(abcd)(efg)(hij)abcdefghij}$，如果我们以 $1$ 为左端点会找到这种分割方案，而如果以 $\ell+1=5$ 为左端点也会找到一种等价方案 $\texttt{abcd(efg)(hij)(abcd)efghij}$，只不过调换了一下顺序。同理我们发现，以 $i+\ell$ 为左端点开始分割的方案跟 $i$ 的方案其实都是循环同构的，因此我们只需要枚举 $i\le \ell$ 即可。这样判断的时间复杂度是 $O(\ell K)=O(n)$，总时间复杂度为 $O(n\log n)$。

:::info[代码]
```cpp
#include <bits/stdc++.h>

using namespace std;

const int N=400005;
int n,K,len; string str;
int sa[N], rk[N], prk[N];
int cnt[N], id[N], rkid[N];
void get_SA()
{
	int m=130;
	for (int i=1;i<=n;i++) cnt[rk[i]=str[i]]++;
	for (int i=1;i<=m;i++) cnt[i]+=cnt[i-1];
	for (int i=n;i;i--) sa[cnt[rk[i]]--]=i;
	for (int k=1;k<n;k<<=1)
	{
		int p=0;
		for (int i=n-k+1;i<=n;i++) id[++p]=i;
		for (int i=1;i<=n;i++) if (sa[i]>k) id[++p]=sa[i]-k;
		for (int i=1;i<=m;i++) cnt[i]=0;
		for (int i=1;i<=n;i++) cnt[rkid[i]=rk[id[i]]]++;
		for (int i=1;i<=m;i++) cnt[i]+=cnt[i-1];
		for (int i=n;i;i--) sa[cnt[rkid[i]]--]=id[i];
		for (int i=1;i<=n;i++) prk[i]=rk[i]; int num=0;
		for (int i=1;i<=n;i++) rk[sa[i]]=(prk[sa[i-1]]==prk[sa[i]] && prk[sa[i-1]+k]==prk[sa[i]+k]) ? num : ++num;
		m=num; if (m==n) return;
	}
}

int L;
bool check(int mid)
{
	for (int i=1;i<=len;i++)
	{
		int run=0; 
		for (int j=1;j<=K;j++) run+=(rk[i+run]>mid) ? len-1 : len;
		if (run>=L) return true;
	}
	return false;
}

int main()
{
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	
	cin >> n >> K >> str; len=(n+K-1)/K;
	str=str+str, str=" "+str; L=n, n<<=1;
	get_SA(); //for (int i=1;i<=n;i++) cout << rk[i] << " ";cout << "\n";

	int l=1,r=n; int res=-1;
	while (l<=r)
	{
		int mid=(l+r)>>1;
		if (check(mid)) res=mid, r=mid-1;
		else l=mid+1;
	}
	int p=sa[res]; 
	for (int i=p,j=1;j<=len;i++,j++) cout << str[i]; cout << "\n";
	
	return 0;
}
```
:::
