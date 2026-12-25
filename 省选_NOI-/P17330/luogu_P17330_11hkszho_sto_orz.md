一道字符串哈希的题目，并不难想。但我不会 $O(n)$ 的解法，菜完了，我将严肃加训。

对于题目中给定的四个条件，我们来逐一分析：

1. 对于条件一，它的意思是说我们在字符串 $s$ 中选择的字串不能为空串。
2. 对于条件二，它的意思是说在 $t$ 中取一段非空的前缀。
3. 对于条件三，则代表在 $s$ 中取的字串长度需要严格大于 $t$ 中取的前缀
4. 条件四是本题中最关键的条件，我们需要详细分析一下。不妨记 $s$ 中取的子串为 $a$，$t$ 中取的前缀为 $b$，那么就有 $a$ 的长度大于 $b$ 的长度，并且将 $a$ 和 $b$ 拼起来之后是一个回文串。其实这里还需要分回文串长度的奇偶性进行讨论，但由于偶数的情况与奇数几乎一样，本文中只讨论奇数的情况。对于一个奇数长度的回文串，它总有一个最中心的字符，由于这里 $a$ 的长度严格大于 $b$ 的长度，那么这个中心字符一定在 $s$ 的某个位置上，我们不妨去枚举这个中心字符，然后对于一个中心字符，它能够拓展到的最长的回文串长度是有单调性的，所以可以用二分和字符串哈希解决。并且如果在 $a$ 上扣掉这个回文串，不难发现剩下来的是 $a$ 的一段前缀，并且如果我们将这段前缀翻转一下，应该能恰好匹配上 $b$。在这里我们也能发现这个前缀的长度同样是有单调性的，同样可以二分加字符串哈希解决。

其实到这里就已经差不多了，现在我们只需要知道怎么统计方案数即可。对于每个位置 $i$，我们统计出来以 $i$ 为结尾时最小的 $j$，使得 $s_{j...i}$ 这个字串反转过来之后能与 $t_{1...i-j+1}$ 这个字串匹配上，记这个 $j$ 为 $pre_i$。然后再去枚举中心字符，得到最长能延申的范围，令这个最长回文串的左端点为 $m$，不难发现对于这个最长回文串，它左边能接上 $pre_{m-1}$ 种合法的子串，那么推广一下，记中心字符为 $o$，那么对于位置 $o$ 的贡献不就是 $pre_{m-1}+pre_{m}+...+pre_{i-1}$ 吗，这直接前缀和一下就好了。

文字可能不易懂，但是图片一定直观啊，放一张图：
![](https://cdn.luogu.com.cn/upload/image_hosting/mmbuorhv.png)

最终时间复杂度 $O(n\log n)$，瓶颈在于二分。

顺带一提，本蒟蒻二分写的并不够熟练，于是在本题中用倍增代替了二分，时间复杂度没变，但常数直接起飞了。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e6+5,B=131,mod=1e9+7;
int n,m,ans;
int a[N],b[N],c[N],pw[N],res[N],sum[N];
string s,t; 
int geta(int l,int r){
	return (a[r]-a[l-1]*pw[r-l+1]%mod+mod)%mod;
}
int getb(int l,int r){
	return (b[l]-b[r+1]*pw[r-l+1]%mod+mod)%mod;
}
int getc(int l,int r){
	return (c[r]-c[l-1]*pw[r-l+1]%mod+mod)%mod;
}
int getsum(int l,int r){
	if(l>0) return sum[r]-sum[l-1];
	return sum[r];
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>s>>t;
	n=s.size(); m=t.size();
	s=' '+s,t=' '+t;
	pw[0]=1;
	for(int i=1;i<=n;i++) pw[i]=(pw[i-1]*B)%mod;
	for(int i=1;i<=n;i++) a[i]=(a[i-1]*B+(s[i]-'a'))%mod;
	for(int i=n;i>=1;i--) b[i]=(b[i+1]*B+(s[i]-'a'))%mod;
	for(int i=1;i<=m;i++) c[i]=(c[i-1]*B+(t[i]-'a'))%mod;
	for(int i=1;i<=n;i++){
		int l,cd=0;
		for(int j=20;j>=0;j--){
			cd+=(1ll<<j);
			l=i-cd+1;
			if(l<1 || cd>m){
				cd-=(1ll<<j);
				continue;
			}
			if(getb(l,i)!=getc(1,cd)) cd-=(1ll<<j);
		}
		sum[i]=cd;
	}
	for(int i=1;i<=n;i++) sum[i]+=sum[i-1];
	for(int i=1;i<=n;i++){
		int l,r,cd=0;
		for(int j=20;j>=0;j--){
			cd+=(1ll<<j);
			l=i-cd+1,r=i+cd-1;
			if(l<1 || r>n){
				cd-=(1ll<<j);
				continue;
			}
			if(geta(l,r)!=getb(l,r)) cd-=(1ll<<j);
		}
		l=i-cd+1;
		ans+=getsum(l-1,i-1);
	}
	for(int i=1;i<=n;i++){
		int l,r,cd=0;
		for(int j=20;j>=0;j--){
			cd+=(1ll<<j);
			l=i-cd+1,r=i+cd;
			if(l<1 || r>n){
				cd-=(1ll<<j);
				continue;
			}
			if(geta(l,r)!=getb(l,r)) cd-=(1ll<<j);
		}
		l=i-cd+1;
		ans+=getsum(l-1,i-1);
	}
	cout<<ans<<'\n';
	return 0;
}

```
