# Solution

考虑使用动态规划。$dp_x$ 表示前 $x$ 本书进行合法划分最小高度是多少。

转移得到：

$$dp_x=\min_{0 \le i < x ,\sum_{j=i+1}^x w_j \le l} \{dp_i+\max_{j=i+1}^x\{h_j\}\}$$

考虑用双指针维护 $i$ 的下界，并且用单调栈维护相同 $i$ 对应的 $\max_{j=i+1}^x\{h_j\}$。


时间复杂度 $O(n \log n)$。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=100000+10;
int n,l,tot,pos,pre[MAXN],w[MAXN],h[MAXN],tag[MAXN<<2],mx[MAXN<<2],dp[MAXN];
stack<int> st;
#define lson (k<<1)
#define rson (k<<1|1)
#define mid (l+r>>1)
void push_down(int k,int l,int r) {return tag[lson]+=tag[k],tag[rson]+=tag[k],mx[lson]+=tag[k],mx[rson]+=tag[k],tag[k]=0,void();}
void update(int k,int l,int r,int x,int y,int v) {
	if(x<=l&&r<=y) return tag[k]+=v,mx[k]+=v,void();
	push_down(k,l,r);
	if(x<=mid) update(lson,l,mid,x,y,v);
	if(y>mid) update(rson,mid+1,r,x,y,v);
	mx[k]=min(mx[lson],mx[rson]);
	return;
}
int query(int k,int l,int r,int x,int y) {
	if(x<=l&&r<=y) return mx[k];
	push_down(k,l,r);
	if(y<=mid) return query(lson,l,mid,x,y);
	if(x>mid) return query(rson,mid+1,r,x,y);
	return min(query(lson,l,mid,x,y),query(rson,mid+1,r,x,y));	
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>l,h[0]=INT_MAX; st.push(0);
	ffor(i,1,n) cin>>h[i]>>w[i],pre[i]=pre[i-1]+w[i];
	update(1,0,n,0,0,h[1]);
	ffor(i,1,n) {
		while(pre[i]-pre[pos]>l) pos++;
		while(h[i]>h[st.top()]) {
			int u=st.top();
			st.pop();
			update(1,0,n,st.top(),u-1,h[i]-h[u]);
		}
		st.push(i);
		dp[i]=query(1,0,n,pos,i-1),update(1,0,n,i,i,dp[i]+h[i+1]);
	}
	cout<<dp[n];
	return 0;
}
```
