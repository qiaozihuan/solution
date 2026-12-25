首先，因为 $a_{i}\le 10^9$ ,所以离散化后使得 $a_{i}\le n$ ，设离散化后有 $cnt$ 种数，将颜色为 $a$ 的下标  push 进一个 `vector` 中。

一下称同一颜色为同一层。

在每一层，因为每一个点可以从任意一个走过来，所以我们可以从左到右**扫两遍**，再从右往左**扫两遍**。**为什么需要两遍**? 因为可能有一种转移是跨过开头或结尾的。所以第一遍将其转移到开头或结尾，第二遍再将它跨过去。

然后，我们考虑相邻两层如何转移。注意到，由于上面的处理。这一层的一个位置可以直接从上一层的离这个点最近的左边或右边的点转移。

最后，处理这一层如何走完。显然最优是顺时针转一圈或逆时针转一圈。做完了。

代码：
```
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=1e6+7;
int n,cnt,a[N],lsh[N];
vector<int> p[N];
ll dp[N],go[N];
inline int dis(int x,int y){
	int len=abs(x-y);
	return min(len,n-len);
}
inline int gap(int x,int y){
	int len=y-x;
	if(len<=0)len+=n;
	return len;
}
inline void calc(int x){
	int len=(int)p[x].size();
	for(int i=1,pre;i<len;i++) pre=(i-1+len)%len,dp[i]=min(dp[i],dp[pre]+dis(p[x][pre],p[x][i]));
	for(int i=1,pre;i<len;i++) pre=(i-1+len)%len,dp[i]=min(dp[i],dp[pre]+dis(p[x][pre],p[x][i]));
	for(int i=len-1,lst;i>=0;i--) lst=(i+1)%len,dp[i]=min(dp[i],dp[lst]+dis(p[x][lst],p[x][i]));
	for(int i=len-1,lst;i>=0;i--) lst=(i+1)%len,dp[i]=min(dp[i],dp[lst]+dis(p[x][lst],p[x][i]));
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr),cout.tie(nullptr);
	cin>>n;
	for(int i=1;i<=n;i++)cin>>a[i],lsh[i]=a[i];
	sort(lsh+1,lsh+n+1);
	cnt=unique(lsh+1,lsh+n+1)-lsh-1;
	for(int i=1;i<=n;i++)a[i]=lower_bound(lsh+1,lsh+cnt+1,a[i])-lsh,p[a[i]].push_back(i);
	p[0].push_back(1);
	for(int i=1;i<=cnt;i++){
		calc(i-1);
		int lst=(int)p[i-1].size(),len=(int)p[i].size(),pos=0;
		for(int j=0,now,nxt,pre;j<len;j++){
			now=p[i][j];
			while(pos<lst&&p[i-1][pos]<now)pos++;
			nxt=(pos==lst?0:pos),pre=(pos==0?lst-1:pos-1);
			go[j]=min(dp[nxt]+dis(p[i-1][nxt],now),dp[pre]+dis(p[i-1][pre],now));
		}
		for(int j=0,pre,nxt;j<len;j++){
			pre=(j+len-1)%len,nxt=(j+1)%len;
			dp[j]=min(go[pre]+n-gap(p[i][pre],p[i][j]),go[nxt]+n-gap(p[i][j],p[i][nxt]));
		}
	}ll ans=4e18;
	for(int i=0;i<(int)p[cnt].size();i++)ans=min(ans,dp[i]);
	cout<<ans;
	return 0;
}
```
