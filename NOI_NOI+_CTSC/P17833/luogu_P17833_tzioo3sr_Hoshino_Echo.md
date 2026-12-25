考虑首先思考一个 $O(n^3)$ 的 dp。本人考场先打了这玩意，发现数对啥也找不出来规律。

那就应该去老实刻画。刻画了半天发现了方案数为 $2$ 当且仅当按照 $nxt$ 链和 $lst$ 链去跳只有一个点不同且差为 $1$。打个暴力发现是对的。那么我们首先预处理一个 $nxt,lst$ 数组然后尝试去刻画。

然后你发现我们可以枚举这个差 $1$ 的位置。显然最后会对你进行一些细节的栏。就是你最后一次可能不需要跳过去。这个非常恶心的处理。然后单独计算左边右边预处理一下就没了。一车细节。写代码时间至少两个半小时。急眼了。

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N=2e6+5;
long long a[N];
int lst[N],nxt[N],ls[N],rs[N],ln[N],rn[N];
long long snxt[N],slst[N];
int solve(int lx,int rx,int ly,int ry){
	if (lx>rx||ly>ry||rx<ly||ry<lx) return 0;
	return min(rx,ry)-max(lx,ly)+1;
}
void work(){
	int n;long long d;
	cin>>n>>d; 
	for(int i=1;i<=n;i++) cin>>a[i];
	int wp=1;
	for(int i=1;i<=n;i++){
		while(a[i]-a[wp]>d) wp++;
		lst[i]=wp;
	}
	wp=n;
	for(int i=n;i>=1;i--){
		while(a[wp]-a[i]>d) wp--;
		nxt[i]=wp;
	}
	for(int i=1;i<=n;i++) ls[i]=ln[i]=n+1,rs[i]=rn[i]=0,slst[i]=snxt[i]=0; 
	for(int i=1;i<=n;i++){
		ls[lst[i]]=min(ls[lst[i]],i);
		ln[nxt[i]]=min(ln[nxt[i]],i);
		rs[lst[i]]=max(rs[lst[i]],i);
		rn[nxt[i]]=max(rn[nxt[i]],i);
	}
	for(int i=1;i<=n;i++){
		snxt[i]++;snxt[i]+=max(rn[i]-ln[i],0);
		if (nxt[i]!=i) if (lst[nxt[i]]==i) snxt[nxt[i]]+=snxt[i];
	}
	for(int i=n;i>=1;i--){
		slst[i]++;slst[i]+=max(rs[i]-ls[i],0);
		if (lst[i]!=i) if (nxt[lst[i]]==i) slst[lst[i]]+=slst[i];
	}
	long long ans=0;
	for(int i=2;i<n-1;i++){
		if (lst[i]==i||nxt[i+1]==i+1) continue;
		long long g1=0,g2=0;
		if (lst[nxt[i+1]]==i) g2+=slst[nxt[i+1]];
		if (nxt[lst[i]]==i+1) g1+=snxt[lst[i]];
		int lp=lst[i]+1,rp=i-1;
		g1+=solve(lp,rp,ln[i+1],rn[i+1]);
		lp=i+2,rp=nxt[i+1]-1;
		g2+=solve(lp,rp,ls[i],rs[i]);
		ans+=g1*g2; 
	}
	cout<<ans<<endl;
}
int main(){
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	int c,t;
	cin>>c>>t;
	while(t--) work(); 
	return 0;
}

```
