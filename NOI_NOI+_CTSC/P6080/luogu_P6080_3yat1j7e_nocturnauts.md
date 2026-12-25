给你一个长度为 $n$ 的序列 $a$ 和一个长度为 $m$ 的序列 $b$，你需要输出所有 $a$ 中的子区间，使得每个子区间的数之间的相对大小关系和 $b$ 相同。

观察到区间长度是定值，字符集很小。我们可以用哈希维护“相对大小关系”。

由此，我们可以对于“目标窗口”，也就是 $b$，以及在序列中维护的“滑动窗口”，也就是 $a$，的每一个出现的编号的出现位置集合分别当成一个串来哈希。

由于此时你存储的哈希的串是排好序的（从 $1$ 到 $s$），我们排查两个窗口的“相对大小关系”是否相同的方法就是：用两个指针（代表两个窗口）从 $1$ 到 $s$ 枚举每个哈希值，如果是 $0$ 就直接忽略，然后比较是否相同。如果有一个不同则关系就是不同的。

$O(s)$ 比较两窗口“关系”和维护窗口，$O(n)$ 扫一遍。总的时间复杂度是 $O(ns)$。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ull unsigned long long
using namespace std;
const int N=1e5+10;
const int base=13331;
int n,k,s,a[N],b[N];
ull ton[30],bon[30],mi[N];
vector<int>ans;
bool check(){
    int cnt1=1,cnt2=1;
    while(cnt1<=s && cnt2 <=s){
        while(cnt1<=s && !ton[cnt1])++cnt1;
        while(cnt2<=s && !bon[cnt2])++cnt2;
        if(ton[cnt1]!=bon[cnt2])return 0;
        else ++cnt1,++cnt2;
    }
    return 1;
}
signed main(){
    //freopen("P6080_7.in","r",stdin);
    //freopen("a.out","w",stdout);
    ios::sync_with_stdio(false);cin.tie(0),cout.tie(0);
    cin>>n>>k>>s;
    for(int i=1;i<=n;++i)cin>>a[i];
    for(int i=1;i<=k;++i)cin>>b[i];
    mi[0]=1;
    for(int i=1;i<N;++i)mi[i]=mi[i-1]*base;
    if(k>n){cout<<0;return 0;}
    for(int i=1;i<=k;++i){
        bon[b[i]]+=mi[k-i];
        ton[a[i]]+=mi[k-i];
    }
    if(check())ans.push_back(1);
    for(int i=k+1;i<=n;++i){
        ton[a[i-k]]-=mi[k-1];
        for(int i=1;i<=s;++i)ton[i]*=base;
        ton[a[i]]+=mi[0];
        
        if(check())ans.push_back(i-k+1);
    }
    cout<<ans.size()<<'\n';
    for(int i:ans)cout<<i<<'\n';
    return 0;
}
```
