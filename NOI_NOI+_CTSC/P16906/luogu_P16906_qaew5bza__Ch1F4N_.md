不妨认为喜欢蓝色时经过的路径是蓝色路径（不包括经过的 $1,2$），喜欢红色时经过的路径是红色路径（不包括经过的 $1,2$），那么答案就是若干 $1,2$ 之间的边和若干条非空的红蓝路径拼接。

红色路径一定形如同色点从小编号走到大编号，然后走向异色点必须从大编号到小编号，蓝色路径与其相反，这启发我们对编号做插入 dp。

**注意红蓝路径除了方向不同没有本质区别，一条红色路径全部反向即可变成蓝色路径**。这启发我们只记录插入 dp 中形成的各类合法红色路径数，最后再选择一些红色路径反向变成蓝色路径。

考虑在插入 dp 中把已经形成的路径按照起点终点的颜色分为四类 $0 \to 0,0 \to 1,1 \to 0,1 \to 1$（黑色是 $0$ 白色是 $1$，这里必须要记录路径形态，只记录 $0$ 度点之类的可能会导致连出环），那么考虑完所有点后我们思考对于四种路径数如何计算还原成方案的数量，**注意到 $1 \to 2$ 或者 $2 \to 1$ 的边可以自由添加，所以我们不妨先确定所有红色路径和蓝色路径之间的先后关系，再添加 $1,2$ 之间的边**，容易发现确定了红色路径和蓝色路径之间的先后关系后，添加 $1,2$ 之间的边的方案唯一。

把四类路径还原成红蓝路径就看每类路径依据起点终点颜色类型可以成为哪些类型的路径即可，这个是简单的。

注意插入 dp 的过程中四类路径其实是知三求一的，因此可以做到 $O(n^4)$，下面的代码是用记搜实现的 dp 过程。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int mod = 1e9+7;
const int maxn = 55;
int n;
int a[maxn];
#define ull unsigned long long
const ull base = 1331;
ull getHash(array<int,4> st){
    ull now=1,res=0;
    for(int i=0;i<4;i++){
        res+=now*(st[i]+1);
        now=now*base;
    }
    return res;
}
unordered_map<ull,int> dp[maxn];
int fac[maxn];
int inv[maxn];
int qpow(int a,int b){
    if(b==0) return 1;
    if(b==1) return a;
    int res=qpow(a,b>>1);
    res=res*res%mod;
    if(b&1) res=res*a%mod;
    return res;
}
int dfs(int h,array<int,4> st){
    if(dp[h].find(getHash(st))!=dp[h].end()) return dp[h][getHash(st)];
    if(h==n+1){
        if(st[0]>0) return dp[h][getHash(st)]=0;
        return dp[h][getHash(st)]=fac[st[0]+st[1]+st[2]+st[3]]*qpow(2,st[3])%mod;
    }else{
        int res=0;
        //点 h 不选
        res+=dfs(h+1,st);
        array<int,4> nst=st;
        nst[(a[h])|(a[h]<<1)]++;
        res+=dfs(h+1,nst);
        //和前面某个匹配
        for(int i=0;i<2;i++){
            if(st[(i<<1)|(a[h])]>0){
                res+=dfs(h+1,st)*st[(i<<1)|(a[h])];
            }
        }
        //和后面某个匹配
        for(int i=0;i<2;i++){
            if(st[(((a[h])^1)<<1)|i]>0){
                array<int,4> nst=st;
                nst[(((a[h])^1)<<1)|i]--;
                nst[((a[h])<<1)|i]++;
                res+=dfs(h+1,nst)*st[(((a[h])^1)<<1)|i];
            }
        }
        for(int i=0;i<2;i++){
            for(int j=0;j<2;j++){
                if(st[(i<<1)|a[h]]>0&&st[(((a[h])^1)<<1)|j]>0){
                    array<int,4> nst=st;
                    nst[(i<<1)|a[h]]--;
                    nst[(((a[h])^1)<<1)|j]--;
                    nst[(i<<1)|j]++;
                    if(i==(a[h]^1)&&j==a[h]){
                        if(st[(i<<1)|a[h]]>1) res+=dfs(h+1,nst)*(st[(i<<1)|a[h]]-1)*st[(((a[h])^1)<<1)|j];
                    }else res+=dfs(h+1,nst)*st[(i<<1)|a[h]]*st[(((a[h])^1)<<1)|j];
                }
            }
        }
        res%=mod;
        return dp[h][getHash(st)]=res;
    }
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n;
    fac[0]=1;
    inv[0]=1;
    for(int i=1;i<=n;i++) fac[i]=fac[i-1]*i%mod,inv[i]=qpow(fac[i],mod-2);
    for(int i=1;i<=n;i++){
        char ty;
        cin>>ty;
        if(ty=='B') a[i]=0;
        else a[i]=1;
    }
    cout<<dfs(3,{0,0,0,0})<<"\n";
    return 0;
}
```
