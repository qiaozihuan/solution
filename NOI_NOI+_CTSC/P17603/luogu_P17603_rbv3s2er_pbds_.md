神了。首先 DP 式子是简单的，设 $c_i$ 是 $[i-m+1,i]$ 区间 $0$ 的个数，则当区间 $[i-m+1,i]$ 没有重复的数时，$f_i=\max(f_{i-1},f_{i-m}+\frac{c_i!}{m^m})$。

首先 $\max$ 还要取模，看着就不能直接模，得维护取模前的值。一般的高精度显然不行，考虑 DP 式子整体乘一个 $m^m$ 在最后取模的时候再除回去，然后用阶乘进制，就是最低位满 $2$ 进 $1$，第二位满 $3$ 进 $1$，以此类推，这样加一个阶乘就是单点加了。然后如果没有这个神必空间限制，你发现可持久化线段树就做完了。

考虑直接维护所有非 $0$ 位，然后由于加的阶乘最多是 $m!$，所以每个数的最高非 $0$ 位最多是 $m+\varepsilon$（显然 $\varepsilon$ 不会超过 $O(\log n)$），而且由于每个位置转移的路径上，后一种转移最多进行 $\frac{n}{m}$ 次，所以每个数最多有 $\frac{n}{m}$ 个非 $0$ 位，综上每个数只有 $O(\sqrt{n})$ 个非 $0$ 位（会根号平衡的人都能知道这个结论吧）。直接 `vector` 暴力模拟即可，时间复杂度 $O(n\sqrt{n})$，`vector` 常数小可以通过。空间复杂度的话，我们发现同一时刻只有 $m$ 个 DP 值有用，再往前的 DP 值直接清掉即可，又因为每个数最多有 $\frac{n}{m}$ 非 $0$ 位，所以空间复杂度 $O(n)$。注意直接使用 `clear` 不会回收内存，需要使用 `shrink_to_fit`。

```cpp
#include<bits/stdc++.h>
using namespace std;
using ull=unsigned long long;
const ull mod=998244353;
vector<pair<unsigned,unsigned>>p[500005];
bitset<500005>is;
const ull fl1=(1ull<<20)-1,fl2=(1ull<<40)-1,fl3=-(1ull<<40);
void add(int st,int pos){
    if(!p[st].size()){
        p[st].push_back({pos,1});
        return;
    }
    for(int i=0;i<=p[st].size();i++){
        if(i==p[st].size()||p[st][i].first>pos){
            p[st].insert(p[st].begin()+i,{pos,1});
            return;
        }
        else if(p[st][i].first==pos){
            p[st][i].second++;
            if(p[st][i].second==p[st][i].first+2){
                p[st].erase(p[st].begin()+i);
                pos++;
                i--;
            }
            else return;
        }
    }
}
int cmpc(int st1,int st2){
    int a=p[st1].size(),b=p[st2].size();
    for(int i=1;i<=min(a,b);i++){
        if(p[st1][a-i]>p[st2][b-i])return 1;
        if(p[st1][a-i]<p[st2][b-i])return -1;
    }
    if(a>b)return 1;
    if(a<b)return -1;
    return 0;
}
ull ksm(ull b,ull k){
    ull ans=1;
    while(k){
        if(k&1)ans=ans*b%mod;
        b=b*b%mod;
        k>>=1;
    }
    return ans;
}
int a[500005],cnts[500005];
int main(){
    ios::sync_with_stdio(0);cin.tie(0);
    int n,m;
    cin>>n>>m;
    int len=0,c2=0;
    for(int i=1;i<=n;i++){
        int c;
        cin>>c;
        a[i]=c;
        if(c==0)len++,is[i]=1;
        else{
            cnts[c]++;
            if(cnts[c]==2)c2++;
        }
        if(i>m&&is[i-m])len--;
        if(i>m&&!is[i-m]){
            cnts[a[i-m]]--;
            if(cnts[a[i-m]]==1)c2--;
        }
        if(i>=m){
            if(c2){
                p[i]=p[i-1];
                p[i-m].clear(),p[i-m].shrink_to_fit();
                continue;
            }
            add(i-m,len==0?0:len-1);
            if(cmpc(i-m,i-1)==1)p[i]=p[i-m];
            else p[i]=p[i-1];
            p[i-m].clear(),p[i-m].shrink_to_fit();
        }
    }
    ull ans=0,z=1;
    int pos=0;
    for(auto[w,c]:p[n]){
        for(int j=pos+1;j<=w+1;j++)z=z*j%mod;
        pos=w+1;
        ans=(ans+c*z)%mod;
    }
    cout<<(ans*ksm(m,mod-m-1))%mod;
}
```
