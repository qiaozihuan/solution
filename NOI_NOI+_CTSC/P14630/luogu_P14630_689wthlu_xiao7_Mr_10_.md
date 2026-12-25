## 前言

和正文无关。

显然我是一个爱思贼谁小脑搏击大脑不知道选哪个最小值的人，先放张自拍。

![](https://cdn.luogu.com.cn/upload/image_hosting/vzdleb5h.png)

考场这题因为这个没做出来无敌了。

## 正文

首先快速定位 $A_L$ 的值很简单，二分答案去判定它的排名，这里检查 $x$ 算的是处理 $A$ 数组中所有 $\le x$ 的数。

检查的话是好做的，可以使用单调栈处理 $H_i$ 作为最小值时的极大区间 $[L_i,R_i]$。为了处理最小值相等的问题，我们钦定 $[L_i,i)$ 的数都**严格大于** $H_i$，另一边 $(i,R_i]$ 都大于等于 $H_i$。底层逻辑可以看做对于一个区间，钦定编号最小的最小值作为枢纽（也就是笛卡尔树的分治中心）。

对于每个 $H_i$ 求出它作为最小值时小于 $x$ 的极大区间长度 $len$，长度在 $1 \sim len$ 的区间都可以。考虑求一个长度为 $t$ 的区间的出现次数，设：

$$x = \min(i-L_i+1,R_i-i+1),y = \max(i-L_i+1,R_i-i+1)$$

则我们有分段函数：

$
f_i(x) = \begin{cases}
  t,& t\le x,\\
  x,& x < t \le y, \\
  x+y-t, & y < t \le x+y-1.
\end{cases}
$

然后就是算一段前缀和，直接等差数列求和即可，不过多赘述。

求出 $A_L$ 后，对每个节点找到权值不小于 $A_L$ 的最短贡献区间，将其作为该节点当前的最小候选加入堆中。每次取出全局最小候选，按照该长度对应的区间数量处理其贡献，再把该节点扩展到下一种区间长度并重新加入堆。

由于同一节点的贡献随区间长度单调递增，堆顶始终是当前所有未处理贡献中的最小值，因此实际上就是对 $n$ 个有序序列做多路归并。

时间复杂度 $O(n \log V + (R-L+1) \log V)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define ll __int128
#define mkp make_pair
const int N=3e5+5;
int n,a[N],kl,kr,L[N],R[N],rt,st[N],ls[N],rs[N],top;
/*
t,t<=x
x,x<t<=y
x+y-t,y<=t<x+y
0,x+y<=t
考虑前缀和
(t+1)*t/2,t<=x 
(x+1)*x/2ll+(t-x)*x,x<t<=y
(x+1)*x/2ll+(y-x)*x+(t-y)(x+y)-(t-y)(y+1+t)/2,y<t<x+y
*/
int qsum(int x,int y,int len){//注意len就是区间长度
	len=min(len,x+y-1);
	if(x>y)swap(x,y);
	if(len<=x)return (len+1)*len/2ll;
	if(x<len&&len<=y)return (x+1)*x/2ll+(len-x)*x;
	if(len<x+y)return (x+1)*x/2ll+(y-x)*x+(len-y)*(x+y)-(len-y)*(y+1+len)/2ll;
	return x*y;
}
int calc(int x,int len){
	int l = L[x],r=R[x];
	return qsum(x-l+1,r-x+1,len)-qsum(x-l+1,r-x+1,len-1);
}
int dfs(int x,int lim){//算一些东西 
	int l = L[x],r = R[x];
	if(l==r){
		if(a[x]<=lim)return 1;
		return 0;
	}int mid = x,ans;
	ans=qsum(x-l+1,r-x+1,lim/a[x]);
	if(l<mid)ans+=dfs(ls[x],lim);
	if(mid<r)ans+=dfs(rs[x],lim);
	return ans;
}
bool check(int lim){
	return (dfs(rt,lim)>=kl);
}
struct Point{
	int id,cnt,val,len;
};
struct cmp{
	bool operator()(Point x,Point y){
		return x.val>y.val;
	}
};
priority_queue <Point,vector<Point>,cmp> q;
signed main(){
	//freopen("rectangle3.in","r",stdin);
	//freopen("answer.out","w",stdout);
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin >> n;	
	for(int i = 1;i <= n;i++)cin >> a[i];
	cin >> kl >> kr;
	for(int i = 1;i <= n;i++){
		while(top&&a[st[top]]>a[i])ls[i]=st[top],top--;
		if(top)L[i]=st[top]+1,rs[st[top]]=i;
		else L[i]=1;st[++top]=i;
	}top=0;
	for(int i = n;i >= 1;i--){
		while(top&&a[st[top]]>=a[i])rs[i]=st[top],top--;
		if(top)R[i]=st[top]-1,ls[st[top]]=i;
		else R[i]=n;st[++top]=i;
	}rt=st[1];
	int l = 1,r = 3e14,ansid = 0;
	while(l<=r){
		int mid=(l+r)>>1ll;
		if(check(mid)){
			ansid=mid;
			r=mid-1;
		}else l=mid+1;
	}int nowt = ansid-1,rnk=dfs(rt,ansid-1);
	for(int i = 1;i <= n;i++){
		int l = L[i],r = R[i],len=(ansid-1)/a[i]+1;
		if(r-l+1>=len)q.push((Point){i,calc(i,len),len*a[i],len});
	}
	while(!q.empty()){
		Point now = q.top();q.pop();
		if(rnk+now.cnt>=kl&&rnk<kl){
			int lim = min(rnk+now.cnt,kr);
			for(int i = kl;i <= lim;i++)cout << now.val << " ";
			rnk+=now.cnt;
			if(rnk>=kr)break;
		}else if(rnk+now.cnt<=kr&&rnk>=kl){
			for(int i = 1;i <= now.cnt;i++)cout << now.val << " ";
			rnk+=now.cnt;
			if(rnk==kr)break;
		}else if(rnk+now.cnt>kr){
			for(int i = rnk+1;i <= kr;i++)cout << now.val << " ";
			break;
		}else rnk+=now.cnt;
		int l = L[now.id],r = R[now.id],clen = now.len+1;
		if(r-l+1>=clen)q.push((Point){now.id,calc(now.id,clen),clen*a[now.id],clen});
	}
	return 0;
}

```
