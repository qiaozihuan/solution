## 题意
序列中有多少区间有绝对众数。

## 思路
考虑枚举众数，先离散化，对于一个众数 $x$，记 $s_i$ 为前 $i$ 个数中 $x$ 出现的次数，那么一个区间的区间众数是 $x$ 的条件为 $2s_r-r>2s_l-l$。

记 $p_i=2s_i-i$，记 $c_i$ 为 $i$ 在 $p$ 中的出现次数，用树状数组维护 $c$，通过差分修改，记 $t$ 为 $c$ 的前缀和，$g$ 为 $t$ 的前缀和，那么答案可以通过 $g$ 求，所以只要树状数组维护三阶前缀和就行，那么开三个树状数组解决，式子可以自己推一下。

## 代码
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N=5e5+10;
int n;
int t1[N<<1],t2[N<<1],t3[N<<1];
#define lobit(x) (x&-x)
int query(int x){
    x+=n+1;
    int ans=0;
    for(int i=x;i>0;i-=lobit(i))
        ans+=t1[i]*(x+1)*(x+2)-t2[i]*(2*x+3)+t3[i];
    return ans>>1;
}
void update(int x,int c){
    x+=n+1;
    for(int i=x;i<=2*n+1;i+=lobit(i))
        t1[i]+=c,
        t2[i]+=c*x,
        t3[i]+=c*x*x;
}
vector <int> v[N];
unordered_map <int,int> mp;
int cnt=0;
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    cin>>n;
    for(int i=1,x;i<=n;i++){
        cin>>x;
        if(!mp[x]) mp[x]=++cnt;
        x=mp[x];
        v[x].push_back(i);
    }
    int ans=0;
    for(int i=1;i<=cnt;i++){
        v[i].push_back(n+1);
        int las=0;
        for(int j=0;j<v[i].size();j++){
            int r=2*j-las,l=2*j-v[i][j];
            ans+=query(r-1)-query(l-1);
            update(l+1,1);
            update(r+1,-1);
            las=v[i][j];
        }
        las=0;
        for(int j=0;j<v[i].size();j++){
            int r=2*j-las,l=2*j-v[i][j];
            update(l+1,-1);
            update(r+1,1);
            las=v[i][j];
        }
    }
    cout<<ans;
    return 0;
}

```
