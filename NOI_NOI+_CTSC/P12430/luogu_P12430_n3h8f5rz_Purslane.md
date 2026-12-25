# Solution

主播终于战胜了这道题。感觉难点全在第一步转化上。

先特判 $l=r$ 的情况。然后看如何单组询问。不妨设 $l=1$，$r=n$。

设 $b_i = \max\{a_i,a_{i+1}\}$。问题的本质是：选择一个 $b_i$，如果 $b_{i-1}$ 和 $b_{i+1}$ 存在就对 $b_i+1$ 做 $\rm checkmax$，然后将 $b_i$ 删掉。

发现一个长度为 $k$ 的 $b_i=B$ 连续段（要求左右两边都不比 $B$ 小），可以通过这个过程变成长度为 $\lfloor \frac{k}{2} \rfloor$ 的 $b_i=B+1$ 的连续段。

所以肯定是贪心，每次选出最小的数将其加一。这样可以建出广义笛卡尔树在上面 DP。

![](https://img.picui.cn/free/2025/05/28/6836938eca05d.png)

这是一个广义笛卡尔树的例子。

而本题希望我们求出区间笛卡尔树信息。

比如我们需要求出 $[l,r]$ 的笛卡尔树。我们考虑求出最大值 $mx$，以及其最靠左和最靠右的出现位置 $lpos$ 和 $rpos$。

1. $[lpos,rpos]$ 之间的笛卡尔树，和全局笛卡尔树对应子树相同。

这个结论是显然的。

2. $[l,lpos)$ 之间的笛卡尔树，和 $[l,n]$ 对应子树相同。$(rpos,r]$ 是同理的。

这个结论依然是显然的。

我们最终只需要求出，把所有数都变成 $mx$ 之后还有多少个，因此只用关心子树信息。

对于类型 $1$，我们可以求出所有 $(i,j)$ 满足：$b_i=b_j$，且 $\min\{b_i,b_j\} > \max_{i < k < j} b_k$，$(i,j)$ 中所有数合并成 $b_i$ 的时候还剩多少个。查询的时候使用前缀和即可。

对于类型 $2$，我们考虑学习笛卡尔树的时候使用的线性建树的方法。维护后若干个数的单调栈，它表示了笛卡尔树上的一条左子树链。插入一个数的时候，会对树的形态产生改变。

假设我们新增了点 $u$，显然对于 $u$ 的所有父亲的 DP 数组都应该被改变。我们可以直接暴力更新。因为 DP 值的总变化量为 $O(n)$。你访问一次，一定会带来一次 DP 的变化。那么复杂度就对了。

代码可能有一些细节，我写的比较丑陋，凑合着看吧。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=3e5+10;
int n,q,a[MAXN],cnt[MAXN],rnk[MAXN],nxt[MAXN];

map<int,vector<int>> occ,qr;
map<int,int> tmp;
pair<int,int> st1[MAXN][20],st2[MAXN][20];
vector<int> qr1[MAXN],qr2[MAXN];

int st[MAXN],dp[MAXN],tot;
int l[MAXN],r[MAXN],mx[MAXN],lpos[MAXN],rpos[MAXN],ans[MAXN];
pair<int,int> query1(int l,int r) {
	int k=__lg(r-l+1);
	return max(st1[l][k],st1[r-(1<<k)+1][k]);	
}
pair<int,int> query2(int l,int r) {
	int k=__lg(r-l+1);
	return max(st2[l][k],st2[r-(1<<k)+1][k]);	
}
int Div(int x,int y) {
	if(y<=30) {
		ffor(i,1,y) x>>=1;
		return x;	
	}
	return 0;	
}
int suf[MAXN];
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>q;
	ffor(i,1,n) cin>>a[i];
    ffor(i,1,q) {
        cin>>l[i]>>r[i];
        if(l[i]==r[i]) mx[i]=a[l[i]];
    }
	n--;
	ffor(i,1,n) a[i]=max(a[i],a[i+1]);
	cnt[1]=1;
	ffor(i,2,n) cnt[i]=cnt[i>>1]+1;
	ffor(i,1,n) st1[i][0]={a[i],i},st2[i][0]={a[i],-i};
	ffor(i,1,19) for(int l=1,r=(1<<i);r<=n;l++,r++) st1[l][i]=max(st1[l][i-1],st1[l+(1<<i-1)][i-1]),st2[l][i]=max(st2[l][i-1],st2[l+(1<<i-1)][i-1]);
	ffor(i,1,q) {
        r[i]--;
        if(l[i]>r[i]) continue ;
		auto pr1=query1(l[i],r[i]),pr2=query2(l[i],r[i]);	
		mx[i]=pr1.first,lpos[i]=-pr2.second,rpos[i]=pr1.second;
		if(a[r[i]]!=mx[i]) qr1[r[i]].push_back(i);
		if(a[l[i]]!=mx[i]) qr2[l[i]].push_back(i);
		qr[mx[i]].push_back(i);
	}
	ffor(i,1,n) rnk[i]=++tmp[a[i]],occ[a[i]].push_back(i);
	
	
	ffor(i,1,n) {
		int lst=0,del=0,lv=0;
		while(tot&&a[i]>a[st[tot]]) lv=a[st[tot]],del=dp[tot],lst=dp[tot],--tot;
		lst=Div(lst,(a[i]-lv))+1;
		if(tot&&a[i]==a[st[tot]]) lv=a[i],nxt[st[tot]]=lst-1,del=dp[tot],lst=dp[tot]+1,--tot;
		++tot,st[tot]=i,dp[tot]=lst;
		roff(i,tot-1,1) {
			int val=dp[i]-Div(del,(a[st[i]]-lv))+Div(dp[i+1],(a[st[i]]-a[st[i+1]]));
			if(val==dp[i]) break ;
			del=dp[i],dp[i]=val,lv=a[st[i]];
		}
		for(auto id:qr1[i]) {
			int l=1,r=tot,res=0;
			while(l<=r) {
				int mid=(l+r>>1);	
				if(a[st[mid]]>=mx[id]) res=mid,l=mid+1;
				else r=mid-1;
			}
			ans[id]+=Div(dp[res+1],(mx[id]-a[st[res+1]]));
		}
	}
	tot=0,memset(dp,0,sizeof(dp)),memset(st,0,sizeof(st));
	
	roff(i,n,1) {
		int lst=0,del=0,lv=0;
		while(tot&&a[i]>a[st[tot]]) lv=a[st[tot]],del=dp[tot],lst=dp[tot],--tot;
		lst=Div(lst,(a[i]-lv))+1;
		if(tot&&a[i]==a[st[tot]]) lv=a[i],del=dp[tot],lst=dp[tot]+1,--tot;
		++tot,st[tot]=i,dp[tot]=lst;
		roff(i,tot-1,1) {
			int val=dp[i]-Div(del,(a[st[i]]-lv))+Div(dp[i+1],(a[st[i]]-a[st[i+1]]));
			if(val==dp[i]) break ;
			del=dp[i],dp[i]=val,lv=a[st[i]];
		}
		for(auto id:qr2[i]) {
			int l=1,r=tot,res=0;
			while(l<=r) {
				int mid=(l+r>>1);	
				if(a[st[mid]]>=mx[id]) res=mid,l=mid+1;
				else r=mid-1;
			}
			ans[id]+=Div(dp[res+1],(mx[id]-a[st[res+1]]));
		}
	}
	
	for(auto pr:qr) {
		int av=pr.first;
		vector<int> vc=occ[av];
		suf[tmp[av]+1]=0;
		roff(i,tmp[av],1) suf[i]=suf[i+1]+nxt[vc[i-1]];
		for(auto qid:pr.second) {
			int lid=rnk[lpos[qid]],rid=rnk[rpos[qid]];
			ans[qid]+=rid-lid+1+suf[lid]-suf[rid];
		}
	}
	
	ffor(i,1,q) cout<<mx[i]+cnt[ans[i]]<<'\n';
	return 0;
}
```
