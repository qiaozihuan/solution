# Solution

复建串串，做个简单题。

首先，如果需要你求出“长度为 $i$ 的、字典序最小的子串的某些信息（比如哈希值）”，显然可以先后缀排序，选字典序最小的、长度 $\ge i$ 的后缀的前 $i$ 个字符就行。

假设这个后缀的位置是 $p$。我们需要求出最小的 $q$，使得 $\text{lcp}(p,q) \ge i$。

发现在后缀排序之后，这样的 $q$ 的排名显然是一个连续的区间，而且随着 $i$ 的递减区间是在合并的。可以使用并查集 $O(1)$ 单次处理。

总体复杂度为 $O(n \log n)$，瓶颈在后缀排序。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=6e5+10,MAXM=1e7+10;
int n,s,a[MAXN],lst[MAXN],sa[MAXN],height[MAXN],rk[MAXN],Rk[MAXN],w[MAXN],cnt[MAXM];
void init(void) {
	ffor(i,0,n) cnt[i]=0;
	ffor(i,1,n) cnt[rk[i]]++;
	ffor(i,1,n) cnt[i]+=cnt[i-1];
	ffor(i,1,n) sa[++cnt[rk[i]-1]]=i;
	return ;	
}
void SA(void) {
	ffor(i,1,n) cnt[a[i]]++;
	ffor(i,1,s) cnt[i]+=cnt[i-1];
	ffor(i,1,n) rk[i]=cnt[a[i]-1]+1;
	init();
	for(int len=1;len<n;len<<=1) {
		ffor(j,0,n) cnt[j]=0,lst[j]=-1;
		ffor(j,1,n) cnt[rk[j]]++;
		ffor(j,1,n) cnt[j]+=cnt[j-1];
		ffor(j,n-len+1,n) if(lst[rk[j]]==-1) w[rk[j]]=Rk[j]=++cnt[rk[j]-1],lst[rk[j]]=0;
		else Rk[j]=w[rk[j]];
		ffor(j,1,n) if(sa[j]-len>=1) {
			int pos=sa[j]-len;
			if(lst[rk[pos]]==-1||rk[pos+len]!=lst[rk[pos]]) w[rk[pos]]=Rk[pos]=++cnt[rk[pos]-1],lst[rk[pos]]=rk[pos+len];
			else Rk[pos]=w[rk[pos]];
		}
		ffor(j,1,n) rk[j]=Rk[j];
		init();
	}
	return ;
}
int fa[MAXN],mn[MAXN],fst[MAXN],ans[MAXN];
vector<pair<int,int>> upd[MAXN];
int find(int k) {return (fa[k]==k)?k:(fa[k]=find(fa[k]));}
void merge(int u,int v) {return u=find(u),v=find(v),fa[v]=u,mn[u]=min(mn[u],mn[v]),void();}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>s>>n;
	if(s==26) {
		string S;
		cin>>S;
		ffor(i,1,n) a[i]=S[i-1]-'a'+1;	
	}
	else ffor(i,1,n) cin>>a[i];
	a[n+1]=-1;
	ffor(i,1,n) fa[i]=i,mn[i]=i;
	SA();
	int lst=0;
	ffor(i,1,n) {
		if(rk[i]==1) continue ;
		if(lst) lst--;
		while(a[i+lst]==a[sa[rk[i]-1]+lst]) lst++;
		upd[lst].push_back({i,sa[rk[i]-1]});
	}
	ffor(i,1,n) {
		int pos=n-sa[i]+1;
		while(pos&&!fst[pos]) fst[pos]=sa[i],pos--;	
	}
	roff(i,n,1) {
		for(auto pr:upd[i]) merge(pr.first,pr.second);
		ans[i]=mn[find(fst[i])];	
	}
	ffor(i,1,n) cout<<ans[i]<<' ';
	return 0;
}
```
