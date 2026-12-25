## 题面解释：
在给定的序列中找出长度最长并相邻两项直接关系满足给定条件的子序列。

## 思路分析：
$f_i$ 表示最后一位在 $i$ 的最长子序列长度，那么知道 $f$ 的值就能求出下一位满足的数量关系，只要在前面的找出满足条件的中 $f_i$ 的最大值直接转移就好。

然后这时我们就可以考虑到用三颗权值线段树维护三种符号，直接转移就好。

最后输出序列只需要倒着扫一遍即可，每次找出最后面一个满足条件的。
## Code
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5e5+10; 
int n,k,tot,ans,dp[N],a[N],num[N],rt[10],tr[N<<4],ls[N<<4],rs[N<<4];
char s[N];
inline int Max(int x,int y){
	if(x>y)return x;
	return y;
}
inline void push_up(int p){
	tr[p]=max(tr[ls[p]],tr[rs[p]]);
	return;
}
inline void upd(int &p,int l,int r,int x,int y){
	if(!p)p=++tot;
	if(l==r){
		tr[p]=max(tr[p],y);
		return;
	}
	int mid=l+r>>1;
	if(x<=mid)upd(ls[p],l,mid,x,y);
	else upd(rs[p],mid+1,r,x,y);
	push_up(p);
	return; 
}
inline int qry(int p,int l,int r,int pl,int pr){
	if(l<=pl&&pr<=r)return tr[p];
	int res=0;
	int mid=pl+pr>>1;
	if(ls[p]&&l<=mid)res=max(res,qry(ls[p],l,r,pl,mid));
	if(rs[p]&&mid<r)res=max(res,qry(rs[p],l,r,mid+1,pr));
	return res;
} 
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>k;
	for(register int i=1;i<=n;i++)
		cin>>a[i];
	for(register int i=1;i<=k;i++)
		cin>>s[i];
	for(register int i=1;i<=n;i++){
		dp[i]=Max(qry(rt[0],a[i],a[i],0,1e6),
		      Max(qry(rt[2],0,a[i]-1,0,1e6),
			  	  qry(rt[1],a[i]+1,1e6,0,1e6)))+1;
		char ch=s[(dp[i]-1)%k+1];
		if(ch=='=')upd(rt[0],0,1e6,a[i],dp[i]);
		if(ch=='>')upd(rt[1],0,1e6,a[i],dp[i]);
		if(ch=='<')upd(rt[2],0,1e6,a[i],dp[i]);
		ans=Max(ans,dp[i]);
	}
	cout<<ans<<'\n';
	for(int i=n,j=ans;j>0;i--){
		char ch=s[(j-1)%k+1];
		if(dp[i]==j&&(j==ans||ch=='='&&a[i]==num[j+1]||ch=='>'&&a[i]>num[j+1]||ch=='<'&&a[i]<num[j+1]))
			num[j--]=a[i];
	}
	for(int i=1;i<=ans;i++)
		cout<<num[i]<<' ';	
	return 0;
} 
```

谢谢！
