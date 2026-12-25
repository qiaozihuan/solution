以下为赛时思路。

这个题可以分为两个子问题：求所有合法区间和所有合法区间的错位相乘结果。

对于第一个子问题，我们可以预处理出所有颜色最左边和最右边的位置，然后把所有相同的颜色的左端点和右端点都设为最左边和最右边的位置。然后我们要处理合法区间，那么对于一个合法区间 $[L,R]$，它当中所有颜色的最左端点和最右端点都必须满足在 $[L,R]$ 之中，那么区间的最左端点和最右端点都可以用稀疏表来处理出来。

但是若不满足怎么办？我们把这当中最左的端点设为 $l$，最右的端点设为 $r$，然后我们令 $L=l$，令 $R=r$，接着再次进行上述判断是否合法，循环到合法即可。因为你每个颜色最多只会贡献一个合法区间，所以最多只会有 $n$ 个合法区间。

对于第二个子问题，我们要求那个式子，因为 $f$ 单调不减，且值域在 $[1,1000]$ 之间，所以 $f$ 可以分成最多 $1000$ 个**同值区间**。

我们令 $f$ 的窗口长度 $len=r-l+1$，其中 $l$，$r$ 为合法区间的左右端点。对于第 $j$ 段 $f$，设它们的位置区间为 $[s_j,e_j]$，权值 $V_j$，则其与窗口 $[1,L]$ 的交集为 $[s_j,\min(e_j,L)]$，对应到 $v$ 的位置区间即为：
$$\begin{aligned}[l+s_j-1,l+\min(e_j,L)-1]\end{aligned}$$

于是题目中的那个式子就可以使用前缀和来预处理了。我们每次遍历所有段计算贡献，一旦某一段的开始位置比 $l$ 大就立刻停止。

::::success[AC code]
```
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=1e6+10;
int st1[N][21],st2[N][21],n,c[N],v[N],f[N],cnt=0;
int LG[N];//在该位置上的区间右端点，区间左端点 
void create(){//预处理区间最小左端点,最大右端点 
	for(int j=1;j<=20;j++){
		for(int i=1;(i+(1<<j))<=n+1;i++){
			st1[i][j]=min(st1[i][j-1],st1[i+(1<<(j-1))][j-1]);
			st2[i][j]=max(st2[i][j-1],st2[i+(1<<(j-1))][j-1]);
		}
	}
}
int nst[N],lst[N];//记录每个颜色出现的最早位置和最晚位置 
inline int ask(int l,int r,int x){
	int k=LG[r-l+1];
	if(x==1)return min(st1[l][k],st1[r-(1<<k)+1][k]);
	else return max(st2[l][k],st2[r-(1<<k)+1][k]);
} 
vector<int> g;//记录所有颜色
struct node{
	int l,r;
}q[N]; 
int s[N];
struct edge{
	int l,r,v;
};
vector<edge> vec;
void init(){
	for(int i=1;i<=n;i++)s[i]=s[i-1]+v[i];
	int L=1;
	for(int i=2;i<=n;i++){
		if(f[i]!=f[i-1]){//将所有的f分段 
			vec.push_back({L,i-1,f[i-1]});
			L=i;
		}
	}
	vec.push_back({L,n,f[n]});
}
inline int query(int L,int R){//查询[L,R]之间v[i]*f[i-L+1]的和 
	int len=R-L+1;
    int res=0;
    for(auto sg:vec){
        if (sg.l>len)break; 
        int sl=sg.l;
        int sr=min(sg.r,len);
        int al=L+sl-1;
        int ar=L+sr-1;
        res+=sg.v*(s[ar]-s[al-1]);
    } 
    return res;
}
signed main(){
	//freopen("interval8.in","r",stdin);
	//freopen("ans.ans","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	for(int i=2;i<=N-10;i++)LG[i]=LG[i/2]+1;
	cin>>n;
	for(int i=1;i<=n;i++){
		nst[i]=1e9;lst[i]=-1e9;
		cin>>c[i];g.push_back(c[i]);
	}
	for(int i=1;i<=n;i++)cin>>v[i];
	for(int i=1;i<=n;i++)cin>>f[i];
	for(int i=1;i<=n;i++){
		nst[c[i]]=min(nst[c[i]],i);
		lst[c[i]]=max(lst[c[i]],i);
		//cout<<nst[c[i]]<<" "<<lst[c[i]]<<" c[i]="<<c[i]<<"\n";
	}
	for(int i=1;i<=n;i++){
		st1[i][0]=nst[c[i]];
		st2[i][0]=lst[c[i]];
	}
	create();
	sort(g.begin(),g.end());
	g.erase(unique(g.begin(),g.end()),g.end());
	for(int x:g){
		int L=nst[x],R=lst[x];
		int minL=ask(L,R,1),maxR=ask(L,R,2);
		L=minL,R=maxR;
		minL=ask(L,R,1);maxR=ask(L,R,2);
		while(minL<L||R<maxR){//暴力跳最短合法区间 
			L=minL,R=maxR;
			minL=ask(L,R,1);maxR=ask(L,R,2);
		}
		q[++cnt]={L,R};
	}
	init();
	int ans=1e17;
	for(int i=1;i<=cnt;i++)ans=min(ans,query(q[i].l,q[i].r));
	cout<<ans<<"\n";
	return 0;
}

```

::::
~~然后这道题就这么被我暴力地干过去了~~。
