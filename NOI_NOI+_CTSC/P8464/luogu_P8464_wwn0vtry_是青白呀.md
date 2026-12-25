考虑直接对最优解进行构造。

首先考虑答案的下界：对于每个本质不同的子串，它都至少要贡献其出现次数的权值，这部分的总和即为 $\frac{n(n+1)}2$。最优情况下，他一定连向和自己的 $lcp=0$，且出现次数为 $1$ 的子串。不妨设本质不同的子串个数为 $t$，则下界是 $\frac{n(n+1)}2+t-2$。

对于 $S$ 中至少存在两个不同字符的平凡情况，我们可以构造出下界。

我们找到首个与 $S_1$ 不同的字符 $S_x$。我们取出串 $[1,n]$ 和 $[x,n]$，并在这两个串之间连边。不难发现，这两个串在 $S$ 中都只出现了 $1$ 次。因此，这条边的权值为 $2$。

对于其他的本质不同的子串，若它的首个字符与 $S_1$ 相同，则将它向 $S_x$ 连边；否则向 $S_1$ 连边，这样每条边两端的串的 $lcp$ 均为 $0$，这部分的总贡献为 $\frac{n(n+1)}2-2+t-2$。因此总贡献达到了下界，是最优的。

$S$ 串全部相等的情况下，恰有 $n$ 个长度不同的本质不同串。此时，我们将所有串都向 $S$ 连边，这样的答案是 $\sum_{i=2}^n i+n-1+\sum_{i=1}^{n-1}i$。

这样做最优的原因是：假设我们存在一条边 $(x,y)$ 满足 $x<y<n$，表示它连接了长度为 $x$ 的子串和长度为 $y$ 的串，此时的贡献为 $n-x+1+n-y+1+x=2n-y+2$。断开它之后，根据连通情况可选择加边 $(x,n)$ 或 $(y,n)$，连接 $x,n$ 的贡献为 $n-x+1+1+x=n+2<2n-y+2$；连接 $y,n$ 的贡献为 $n-y+1+1+y=n+2<2n-y+2$，修改后均更优。因此全部向 $n$ 连边是最优的。

于是我们只需要求出 $S$ 中本质不同子串的数目 $t$ 即可。可以使用 SA，有 $t=\frac{n(n+1)}2-\sum_{i=2}^n ht_i$。时间复杂度 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
#define rep(i,j,k) for(int i=j;i<=k;i++)
#define repp(i,j,k) for(int i=j;i>=k;i--)
#define ls(x) (x<<1)
#define rs(x) ((x<<1)|1)
#define mp make_pair
#define sec second
#define fir first
#define pii pair<int,int>
#define lowbit(i) i&-i
#define int long long 
using namespace std;
typedef long long ll;
const int N=2e5+5,M=105,inf=1e9+7,mo=998244353;
void read(int &p){
	int x=0,w=1;
	char ch=0;
	while(!isdigit(ch)){
		if(ch=='-')w=-1;
		ch=getchar();
	}
	while(isdigit(ch)){
		x=(x<<1)+(x<<3)+ch-'0';
		ch=getchar();
	}
	p=x*w;
}
int n;
char s[N];
int sa[N],tp[N],rk[N],ht[N],tax[N];
bool cmps(int x,int y){
	return rk[x]<rk[y];
} 
void qsort(){
	int upp=max(n,26ll);
	rep(i,0,upp)
	    tax[i]=0;
	rep(i,1,n)
	    tax[rk[i]]++;
	rep(i,1,upp)
	    tax[i]+=tax[i-1];
	repp(i,n,1)
	    sa[tax[rk[tp[i]]]--]=tp[i];
}
void sa_sort(){
	rep(i,1,n)
	    rk[i]=s[i]-'a'+1,sa[i]=i;
	sort(sa+1,sa+n+1,cmps);
	for(int w=1;w;w*=2){
		int cnt=0;
		rep(i,n-w+1,n)
		    tp[++cnt]=i;
		rep(i,1,n)
		    if(sa[i]-w>=1)tp[++cnt]=sa[i]-w;
		qsort();
		memcpy(tp,rk,sizeof(rk));
		cnt=1,rk[sa[1]]=1;
		rep(i,2,n){
			if(tp[sa[i]]==tp[sa[i-1]]&&sa[i]+w<=n&&sa[i-1]+w<=n&&tp[sa[i]+w]==tp[sa[i-1]+w])rk[sa[i]]=cnt;
			else rk[sa[i]]=++cnt;
		}
		if(cnt>=n)break;
	}
}
void get_ht(){
	int len=0;
	rep(i,1,n){
		if(rk[i]==1)continue;
		if(len)len--;
		int j=sa[rk[i]-1];
		while(i+len<=n&&j+len<=n&&s[i+len]==s[j+len])
		    len++;
		ht[rk[i]]=len; 
	}
}
signed main(){
	read(n);
	scanf("%s",s+1);
	bool sme=1;
	rep(i,2,n)
	    sme&=(s[i]==s[1]);
	if(sme){
		int ans=n-1;
		rep(i,1,n-1)
		    ans+=i;
		rep(i,2,n)
		    ans+=i;
		printf("%lld\n",ans);
	    return 0;
	}
	sa_sort(),get_ht();
	int ans=n*(n+1)/2;
	rep(i,2,n)
	    ans-=ht[i];
	ans+=n*(n+1)/2-2;
	printf("%lld\n",ans);
	return 0;
}
```
