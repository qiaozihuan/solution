# P17404 [ICPC2018 Shenyang R] Renaissance Past in Nancy
## 题目描述
给定 $n$ 个市场，每个市场对应一组物品，第 $i$ 个市场最多可以购买 $a_i$ 个法棍，单个法棍的价格为 $b_i$。

接下来一共有 $m$ 组查询，每组查询给出 $lp,rp,c$。本题查询带有加密机制，需要利用上一次查询输出的答案 $last$ 计算出真实的查询区间 $[l,r]$。
对于解密完成后的区间 $l$ 到 $r$，我们只能选取区间内这些市场的法棍，每个市场购买数量不能超过该市场给定的上限，求总花费不超过 $c$ 的选取方案总数量，最终结果对 $10^9+7$ 取模。

数据范围：
$1 \le n,m \le 1000$，$1 \le a_i,b_i,c \le 1000$。题目保证 $n>100$ 或者 $m>100$ 的测试点数量不超过10组。

## 算法分析
这道题的核心模型是区间多重背包。普通多重背包的做法只能处理从1到i的前缀物品，而本题需要任意区间 $[l,r]$ 的背包结果，直接暴力对每个区间跑背包会超时，这里使用生成函数的数学性质进行预处理。

对于一组最多选 $a$ 件、单价为 $b$ 的物品，它的生成函数：
$$
F(x)=1+x^{b}+x^{2b}+\dots +x^{ab}
$$
等比数列求和变形得到：
$$
F(x)=\frac{1-x^{b(a+1)}}{1-x^b}
$$
分母 $\dfrac{1}{1-x^b}$ 对应的就是完全背包，等价于把重量 $b$ 做一次完全背包的插入操作；分子 $1-x^{b(a+1)}$ 代表容斥，把选到 $a+1$ 件及以上的非法方案全部减去，对应删除重量 $b(a+1)$。

我们定义 $f[i]$ 代表前 $i$ 个市场做完多重背包之后的dp数组；再定义对偶数组 $g[i]$，用来分离前缀生成函数，实现区间拆分。
区间 $[l,r]$ 的背包生成函数等价于 $g[l-1]$ 和 $f[r]$ 的卷积。

为了快速统计总花费小于等于 $c$ 的方案，我们对 $f$ 数组做一遍前缀和，$f[i][x]$ 就代表前 $i$ 个市场总代价不超过 $x$ 的方案数。

处理查询的时候，首先使用题目给出的加密公式算出真实的左右端点，两个数组做卷积累加得到答案，保存本次答案存入 $last$，供下一组查询解密使用。

时间复杂度：预处理 $O(nV)$，单次查询 $O(V)$，总复杂度 $O(T(nV+mV))$，$V=1000$，可以轻松通过本题全部数据。

## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int mod=1000000007;
const int V=1000;

void insert(vector<int>&f,int w){
    for(int i=w;i<=V;i++){
        f[i]=(f[i]+f[i-w])%mod;
    }
}

void remove(vector<int>&f,int w){
    for(int i=V;i>=w;i--){
        f[i]=(f[i]-f[i-w]+mod)%mod;
    }
}

int main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    int T;
    cin>>T;
    for(int cas=1;cas<=T;cas++){
        int n,m;
        cin>>n>>m;
        vector<vector<int>>f(n+1,vector<int>(V+1,0));
        vector<vector<int>>g(n+1,vector<int>(V+1,0));
        f[0][0]=1;
        g[0][0]=1;
        for(int i=1;i<=n;i++){
            int a,b;
            cin>>a>>b;
            f[i]=f[i-1];
            g[i]=g[i-1];
            insert(f[i],b);
            remove(f[i],b*(a+1));
            remove(g[i],b);
            insert(g[i],b*(a+1));
        }
        for(int i=1;i<=n;i++){
            for(int j=1;j<=V;j++){
                f[i][j]=(f[i][j]+f[i][j-1])%mod;
            }
        }
        int last=0;
        cout<<"Case #"<<cas<<":\n";
        while(m--){
            int lp,rp,c;
            cin>>lp>>rp>>c;
            int t1=(lp+last)%n+1;
            int t2=(rp+last)%n+1;
            int l=min(t1,t2);
            int r=max(t1,t2);
            ll res=0;
            for(int i=0;i<=c;i++){
                res=(res+(ll)g[l-1][i]*f[r][c-i])%mod;
            }
            last=(int)res;
            cout<<res<<'\n';
        }
    }
    return 0;
}
