题意：

给定两个序列 $a_0,a_1,\cdots a_{n-1}$ 与 $b_1,b_2,\cdots b_{n-1}$，要求 $2^{a_0},2^{a_1},\cdots,2^{a_{n-1}}$ 和 $2^{b_0},2^{b_1},\cdots,2^{b_{n-1}}$ 的 $\max$ 卷积。

做法：
首先，由于卷积是对称的，那么可以只求出前 $n$ 项，将两个序列反转，之后求出的前 $n$ 项就是原序列的后 $n$ 项。

之后，$2^i$ 具有很多良好的性质，比如因为两个更小的加起来都比不上更大的，所以可以贪心让最大的尽可能大，之后让次大的尽可能大。那么由于只要求前 $n$ 项，假设要求第 $i$ 项，那么最大的就是 $\max(\{a_1,a_2,\cdots,a_i,b_1,b_2,\cdots,b_i\})$，于是，问题转化为了要在保证最大值能取到 $\max(\{a_1,a_2,\cdots,a_i,b_1,b_2,\cdots,b_i\})$ 时最大化次大值。

考虑按照 $\max(\{a_1,a_2,\cdots,a_i,b_1,b_2,\cdots,b_i\})$ 将原序列分为若干段，对于每一段计算答案，那么假设段长为 $len$ ，那么次大值一定在前 $len$ 个数中。将这些数从大到小排序，之后依次遍历所有数。不妨设这个数是 $b_k$ ，那么就是在 $a_j=\max(\{a_1,a_2,\cdots,a_i,b_1,b_2,\cdots,b_i\})$ 时更新 $j+k$ 时的答案，那么可以使用 $bitset$ 来记录每一个数是不是 $\max(\{a_1,a_2,\cdots,a_i,b_1,b_2,\cdots,b_i\})$ 和每一个位置的答案有没有被确定，那么，更新的位置就是 $a_i$ 中是 $\max(\{a_1,a_2,\cdots,a_i,b_1,b_2,\cdots,b_i\})$ 的位置左移 $k$ 和没有被确定答案的位置的交。

直接使用 $bitset$ 即可，时间复杂度 $O(\frac{n^2}{w})$，可以通过，代码如下。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int mod=998244353;
int qpow(int a,int b){
    int ans=1;
    while(b){
        if(b&1)ans=1ll*ans*a%mod;
        a=1ll*a*a%mod;
        b>>=1;
    }
    return ans;
}
int a[100005],b[100005],n,mx[100005];
vector<int>solve(){
    vector<int>ans(n+1);
    for(int i=1;i<=n;i++){
        mx[i]=max({mx[i-1],a[i],b[i]});
    }
    for(int i=1;i<=n;i++){
        int r=i;
        while(r+1<=n&&mx[r+1]==mx[r])r++;
        int len=r-i+1;
        bitset<100005>A,B,vis;
        for(int j=i;j<=r;j++){
            vis.set(j);
            if(a[j]==mx[i]){
                A.set(j);
            }
            if(b[j]==mx[i]){
                B.set(j);
            }
        }
        vector<tuple<int,int,int> >ve;
        for(int i=1;i<=len;i++){
            ve.push_back({a[i],i,0});
            ve.push_back({b[i],i,1});
        }
        sort(ve.rbegin(),ve.rend());
        for(auto [val,pos,tp]:ve){
            if(tp==0){
                auto pub=vis&(B<<(pos-1));
                while(pub.any()){
                    auto u=pub._Find_first();
                    vis[u]=0;
                    ans[u]=qpow(2,val);
                    pub[u]=0;
                }
            }else{
                auto pub=vis&(A<<(pos-1));
                while(pub.any()){
                    auto u=pub._Find_first();
                    vis[u]=0;
                    ans[u]=qpow(2,val);
                    pub[u]=0;
                }
            }
        }
        i=r;
    }
    for(int i=1;i<=n;i++){
        ans[i]=(ans[i]+qpow(2,mx[i]))%mod;
    }
    ans.erase(ans.begin());
    return ans;
}
int main(){
    cin>>n;
    for(int i=1;i<=n;i++){
        cin>>a[i];
    }
    for(int i=1;i<=n;i++){
        cin>>b[i];
    }
    vector<int>ans=solve();
    reverse(a+1,a+n+1);
    reverse(b+1,b+n+1);
    vector<int>ans2=solve();
    ans2.pop_back();
    reverse(ans2.begin(),ans2.end());
    for(int a:ans)cout<<a<<' ';
    for(int a:ans2)cout<<a<<' ';
}
```
