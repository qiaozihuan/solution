对于这个题目，一个观察是，如果确定了前 $i$ 个数，那么，第 $i+1$ 个数也是能被确定的，因为 $a_1+a_{i+1}$ 是剩下的和中最小的数。

所以说我们现在的任务是，求出前几个数字。可以发现前 $3$ 个数构成三组和，我们只要知道它们两两的和就能解出它们。并且，$a_1+a_2$ 和 $a_1+a_3$ 是数组中最小的两个数。

现在的任务就是枚举一些数来作为 $a_2+a_3$，检验是好办的，复杂度为 $O(n^2)$。注意到如果枚举所有数，复杂度将会达到 $O(n^4)$，观察到 $a_2+a_3$ 最多排名 $n$，所以说枚举前 $n$ 个数即可。

代码很好写：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define rep(i,l,r) for(int i=(l);i<=(r);i++)
#define per(i,r,l) for(int i=(r);i>=(l);i--)
#define N 310
int n,a[101114],ans[N],t[N],op[101114];
multiset<int>st;
void calc(int id,int opt=0){
    if((a[1]+a[2]+a[id])&1)return;
    int tmp=(a[1]+a[2]+a[id])/2;
    ans[1]=tmp-a[id];ans[2]=tmp-a[2];ans[3]=tmp-a[1];
    if(ans[1]<=0||ans[2]<=0||ans[3]<=0)return;
    st.clear();
    rep(i,3,n*(n-1)/2)if(i!=id){st.insert(a[i]);}
    rep(i,4,n){
        auto it=st.begin();
        int val=*it;st.erase(it);
        ans[i]=val-ans[1];if(ans[i]<=0)return;
        rep(j,2,i-1)if(*st.lower_bound(ans[i]+ans[j])!=ans[i]+ans[j])return;
        rep(j,2,i-1)st.erase(st.find(ans[i]+ans[j]));
    }
    rep(i,1,n)t[i]=ans[i];
    sort(t+1,t+n+1);
    rep(i,1,n)if(t[i]!=ans[i])return;
    op[id]=1;
    if(opt){rep(i,1,n)cout<<ans[i]<<' ';cout<<'\n';}
}
signed main(){
    cin>>n;
    rep(i,1,n*(n-1)/2)cin>>a[i];
    sort(a+1,a+n*(n-1)/2+1);
    if(n==2){
        cout<<(a[1]-1)<<'\n';
        rep(i,1,a[1]-1){cout<<i<<' '<<a[1]-i<<'\n';}
        return 0;
    }
    rep(i,3,n)if(i==3||a[i]!=a[i-1])calc(i);
    int s=0;rep(i,1,n)s+=op[i];
    cout<<s<<'\n';
    rep(i,3,n){if(op[i])calc(i,1);}
    return 0;
}
```
