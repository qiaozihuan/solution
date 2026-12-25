应该算猫树分治的模板题目。

先讲一下猫树分治的大概步骤：

# 离线

考虑先分治，对于 $l \leq mid$ 的询问，划分到左边处理，对于 $r > mid$ 的询问，划分到右边处理。

那么对于横跨 $mid$ 的询问呢？

考虑从 $mid$ 开始依次向左/右遍历，遇到一个询问端点就把当前答案记下来，最后再合并。

# 复杂度

考虑用一个队列存储所有询问，通过传递指针的方式让询问至多在一个队列中出现，便利时用到的结构可以清空，假设用某种数据结构维护的空间是 $O(a)$，那么空间复杂度是 $O(n + q + a)$ 的。

每个询问最多被分治 $\log n$ 遍，每个区间最多被递归 $\log n$ 层，假设用某种数据结构维护答案合并是 $O(a)$，那么询问复杂度是 $O(q \log n + n \log n \times a + q \times a)$（线段树 $O(q \log n \times a + n)$）。

# 回到本题

这一题我们要合并的信息是一个背包，直接 $O(t)$合并即可。

```cpp
#include<bits/stdc++.h>
#define int long long
const int mod = 1e9+7;
using namespace std;
const int maxn = 4e4+4;
const int maxt = 204;
const int maxm = 2e5+114;
int dp[maxn][maxt];
int ans[maxm],w[maxn],v[maxn];
struct query{
    int l,r,id,t;
};
void solve(int l,int r,queue<query> &s){
    if(s.size()==0||l>r) return ;
    if(l==r){
        while(s.size()>0){
        	if(s.front().t>=w[l])
            	ans[s.front().id]=v[l];
            else
            	ans[s.front().id]=0;
            s.pop();
        }
        return ;
    }
    int mid=(l+r)/2;
    queue<query> L,R,M;
    while(s.size()>0){
        int lt=s.front().l,rt=s.front().r;
        if(rt<=mid){
            L.push(s.front());
        }
        else if(lt>mid){
            R.push(s.front());
        }
        else{
            M.push(s.front());
        }
        s.pop();
    }
    solve(l,mid,L);
    solve(mid+1,r,R);
    for(int i=l;i<=r;i++)
    	for(int j=0;j<maxt;j++) dp[i][j]=0;
    for(int i=mid;i>=l;i--){
    	for(int j=0;j<maxt;j++){
    	    if(i!=mid)
    	        dp[i][j]=dp[i+1][j];
    		if(j>=w[i]){
    			if(i!=mid)
    				dp[i][j]=max(dp[i+1][j],dp[i+1][j-w[i]]+v[i]);
    			else
    				dp[i][j]=v[i];
			}
		}    
    }
	for(int i=mid+1;i<=r;i++){
		for(int j=0;j<maxt;j++){
		    if(i!=mid+1)
		        dp[i][j]=dp[i-1][j];
			if(j>=w[i]){
				if(i!=mid+1)
    				dp[i][j]=max(dp[i-1][j],dp[i-1][j-w[i]]+v[i]);
    			else
    				dp[i][j]=v[i];
			}
		}
	}
    while(M.size()>0){
        int lt=M.front().l,rt=M.front().r,t=M.front().t;
        for(int j=0;j<=t;j++){
			ans[M.front().id]=max(ans[M.front().id],dp[lt][j]+dp[rt][t-j]); 
		} 
        M.pop();
    }
}
int n,m;
queue<query> S;
signed main(){
ios::sync_with_stdio(0);
cin.tie(0);
cout.tie(0);
cin>>n>>m;
for(int i=1;i<=n;i++) cin>>w[i];
for(int i=1;i<=n;i++) cin>>v[i];
for(int i=1;i<=m;i++){
    query Q;
    cin>>Q.l>>Q.r>>Q.t;
    Q.id=i;
    S.push(Q);
}
solve(1,n,S);
for(int i=1;i<=m;i++){
    cout<<ans[i]<<'\n';
}
return 0;
}
```

时间复杂度 $O(n \log n \times t + m \log n + m \times t)$ 空间复杂度 $O(n + m + n \times t)$。
