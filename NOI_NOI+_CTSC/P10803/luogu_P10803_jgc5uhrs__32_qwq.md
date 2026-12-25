容易想到答案只有两种形式：

- 两点之间的曼哈顿距离，如果可以到的话，显然用个 RMQ 求两行之间所有行的 $l_{min}$ 不小于两端的 $y$ 的最小值即可。

- 快速换行之后走曼哈顿距离，如果直接普通换行的话，就变成曼哈顿距离了。

因为需要快速换行，我们肯定不能用普通的规则，所以更进一步地，容易想到在这种情况下，只会有行头和行尾会有用，中间的点一定是在曼哈顿上经过的，这样我们就把有用的状态数减少到了 $O(n)$。

对于每个状态，我们显然可以快速求出曼哈顿距离，然后对答案造成的贡献。对于特殊换行，我们上下左右走一下即可。

- 对于行头：

向右走，走到的是行尾；向左走，走到的是上一行的行尾；向上走，走到的是上一行的行头；向下走，走到的是下一行的行头。

- 对于行尾：

向右走，走到的是下一行的行头；向左走，走到的是这一行的行头；向上走，走到第一个 $l$ 小于它的行头；向下走同理。

向上向下走的目的地可以借助我们最先求出的 RMQ 直接二分求解。

起点同理向上下左右走都要判一下，只是上下的时候走到第一个 $l$ 小于它的位置前的也要判，因为可能会出现 $sy<l_i<l_{sx}$，此时显然不等价于走到该行的行尾再向上向下走，这个步数显然是不优的。

对于每个状态，我们显然只需要起点到它的最小值，优先队列 BFS 即可。

```cpp
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
using namespace std;
const int N=1e6+5;
int n,sx,sy,tx,ty,l[N],st[20][N],Log[N],ans=1e18,pre[N],suf[N];
bool vis[N<<1];
int qmin(int l,int r){
	if(l>r) swap(l,r);
	int k=Log[r-l+1];
	return min(st[k][l],st[k][r-(1<<k)+1]);
}
priority_queue<pair<int,int> > q;
void BFS(){
	q.emplace(make_pair(-abs(sy-1),sx));
	q.emplace(make_pair(-abs(l[sx]-sy),sx+n));
	for(int i=sx-1;i>=1;--i){
		if(l[i]<sy){
			q.emplace(make_pair(-abs(sx-i),i+n));
			break;
		}
		q.emplace(make_pair(-(abs(sx-i)+abs(l[i]-sy)),i+n));
	}
	for(int i=sx+1;i<=n;++i){
		if(l[i]<sy){
			q.emplace(make_pair(-abs(sx-i),i+n));
			break;
		}
		q.emplace(make_pair(-(abs(sx-i)+abs(l[i]-sy)),i+n));
	}
	while(q.size()){
		int u=q.top().second,s=-q.top().first;
		q.pop();
		if(vis[u]) continue;
		vis[u]=1;
		if(u<=n){
			ans=min(ans,s+abs(tx-u)+abs(ty-1));
			q.emplace(make_pair(-(s+abs(l[u]-1)),u+n));
			if(u>1){
				q.emplace(make_pair(-(s+1),u-1+n));
				q.emplace(make_pair(-(s+1),u-1));
			}
			if(u<n) q.emplace(make_pair(-(s+1),u+1));
		} else{
			if(qmin(u-n,tx)>=min(l[u-n],ty)) ans=min(ans,s+abs((u-n)-tx)+abs(l[u-n]-ty));
			q.emplace(make_pair(-(s+abs(l[u-n]-1)),u-n));
			if(u-n<n) q.emplace(make_pair(-(s+1),u+1-n));
			if(pre[u-n]) q.emplace(make_pair(-(s+(abs((u-n)-pre[u-n]))),pre[u-n]+n));
			if(suf[u-n]) q.emplace(make_pair(-(s+(abs((u-n)-suf[u-n]))),suf[u-n]+n));
		}
	}
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>n>>sx>>sy>>tx>>ty;
	for(int i=1;i<=n;++i) cin>>l[i],++l[i];
	for(int i=2;i<=n;++i) Log[i]=Log[i>>1]+1;
	for(int i=1;i<=n;++i) st[0][i]=l[i];
	for(int j=1;j<=Log[n];++j) for(int i=1;i+(1<<j)-1<=n;++i) st[j][i]=min(st[j-1][i],st[j-1][i+(1<<j-1)]);
	if(qmin(sx,tx)>=min(sy,ty)) ans=min(ans,abs(sx-tx)+abs(sy-ty));
	for(int i=1;i<=n;++i){
		if(i>1&&qmin(1,i-1)<l[i]){
			int L=1,R=i-1;
			while(L<R){
				int mid=L+R+1>>1;
				if(qmin(mid,i-1)<l[i]) L=mid;
				else R=mid-1;
			}
			pre[i]=R;
		}
		if(i<n&&qmin(i+1,n)<l[i]){
			int L=i+1,R=n;
			while(L<R){
				int mid=L+R>>1;
				if(qmin(i+1,mid)<l[i]) R=mid;
				else L=mid+1;
			}
			suf[i]=R;
		}
	}
	BFS();
	cout<<ans<<endl;
	return 0;
}
```
