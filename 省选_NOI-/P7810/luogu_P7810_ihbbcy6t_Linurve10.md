### 思路

看到这是一个序列分段问题，我们直接经典起手，设 $dp_i$ 为前 $i$ 个数最多可以分成多少段，则有：

$$dp_i = \max_{a_i>a_j,\gcd(a_i,a_j)>1,i>j} dp_{j-1}+1$$

这是 $O(n^2 \log V)$ 的，显然过不了，考虑优化。

注意到 $\gcd(a_i,a_j)>1$ 等价于 $a_i$ 和 $a_j$ 有相同质因数，那我们可以对每个本质不同的的质因数开一个值域树状数组，然后对 $a_j$ 进行质因数分解，在 $a_j$ 的每个质因数的树状数组的 $a_j$ 位置上插入 $dp_{j-1}$，这样就可以查询与 $a_i$ 有相同质因数且小于 $a_i$ 的 $a_j$ 中的 $dp_{j-1}$ 的最大值了。

由于值域达到了 $10^9$，所以我们需要离散化，并且使用 `unordered_map` 代替数组实现树状数组，时间复杂度为 $O(n \omega(V)\log^2n)$，$\omega$ 函数为一个数的本质不同质因数个数。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
#define lb(x) x&-x
using namespace std;
int n,m;
int a[100005],dp[100005],b[100005],bh[100005],cnt;
int prime[100005],len;
bool p[100005];
vector<int> vec;
unordered_map<int,int> tree[100005],tree1[500005],mp;
void init(){
    for(int i=2;i<=100000;i++){
        if(!p[i]){
            for(int j=i+i;j<=100000;j+=i) p[j]=1;
            prime[++len]=i;
        }
    }
}
void change(int num,int x,int k){
    for(int i=x;i<=n;i+=lb(i)) tree[num][i]=max(tree[num][i],k);
}
int sc(int num,int x){
    int res=-1;
    for(int i=x;i;i-=lb(i)) res=max(res,tree[num][i]);
    return res;
}
void change1(int num,int x,int k){
    for(int i=x;i<=n;i+=lb(i)) tree1[num][i]=max(tree1[num][i],k);
}
int sc1(int num,int x){
    int res=-1;
    for(int i=x;i;i-=lb(i)) res=max(res,tree1[num][i]);
    return res;
}
signed main(){
    scanf("%lld",&n);
    init();
    for(int i=1;i<=n;i++){
        scanf("%lld",&a[i]);
        b[i]=a[i];
    }
    sort(b+1,b+n+1);
    m=unique(b+1,b+n+1)-b-1;
    for(int i=1;i<=n;i++) bh[i]=lower_bound(b+1,b+m+1,a[i])-b;
    memset(dp,-1,sizeof dp);
    dp[1]=dp[0]=0;
    for(int i=1;i<=n;i++){
        int x=a[i];
        for(int j=1;j<=len&&prime[j]*prime[j]<=x;j++){
            if(x%prime[j]==0) vec.push_back(prime[j]),x/=prime[j];
            while(x%prime[j]==0) x/=prime[j];
        }
        if(x>1&&x<=100000) vec.push_back(x);
        else if(x>1){
            if(mp[x]){
                int kk=sc1(mp[x],bh[i]-1);
                if(kk) dp[i]=max(dp[i],kk);
            }
            else mp[x]=++cnt;
            if(dp[i-1]>0||i==1) change1(mp[x],bh[i],dp[i-1]+1);
        }
        for(auto t:vec){
            if(tree[t].size()){
                int kk=sc(t,bh[i]-1);
                if(kk) dp[i]=max(dp[i],kk);
            }
            if(dp[i-1]>0||i==1) change(t,bh[i],dp[i-1]+1);
        }
        vec.clear();
    }
    printf("%lld",dp[n]==0?-1:dp[n]);
	return 0;
} // Inoue Takina
```
