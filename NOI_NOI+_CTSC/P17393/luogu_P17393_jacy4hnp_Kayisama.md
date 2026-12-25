:::error[注意]
本题解**完全**由 gpt5.6sol 生成，请审核大大明察。
:::

# P17393 [ICPC 2018 Shenyang R] Sequences Generator 题解

## 题目大意

芯片生成一个长度为 $n$ 的随机序列。

对于每个位置 $i$，题目给出了该位置生成各个数字的概率。每个位置最多只有 $10$ 个数字的概率非零。

给定长度为 $m$ 的密码序列：

$$
B=(b_1,b_2,\ldots,b_m)
$$

对于每个起点 $s\in[1,n-m+1]$，求随机序列的连续子序列 $[s,s+m-1]$ 恰好等于密码序列 $B$ 的概率。

---

## 朴素做法

设 $p_{i,j}$ 表示随机序列第 $i$ 个位置生成数字 $j$ 的概率。

由于各个位置相互独立，对于起点 $s$，答案为：

$$
\operatorname{ans}_s
=
\prod_{j=1}^{m}p_{s+j-1,b_j}
$$

直接枚举每个起点，再枚举密码中的每个位置，时间复杂度为：

$$
O(nm)
$$

无法通过本题。

---

## 选出每个位置概率最大的数字

对于随机序列的每个位置 $i$，定义：

- $a_i$：第 $i$ 个位置概率最大的数字；
- $q_i=p_{i,a_i}$：对应的最大概率。

如果有多个数字的概率相同，可以任选其中一个作为 $a_i$。

由此构造出一个确定的序列：

$$
A=(a_1,a_2,\ldots,a_n)
$$

考虑将密码序列 $B$ 与 $A$ 中从位置 $s$ 开始的长度为 $m$ 的子串对齐。

对于密码中的位置 $j$：

- 如果 $b_j=a_{s+j-1}$，称这个位置匹配；
- 如果 $b_j\ne a_{s+j-1}$，称这个位置失配。

匹配位置对应的概率就是该位置的最大概率 $q_{s+j-1}$。

---

## 失配位置的概率上界

对于任意失配位置，其所选择数字的概率一定不超过 $\frac12$。

假设在随机序列的某个位置 $i$，存在一个不是 $a_i$ 的数字 $x$，满足：

$$
p_{i,x}>\frac12
$$

因为所有数字的概率之和为 $1$，所以其他数字的概率之和小于 $\frac12$。这说明 $x$ 必然是唯一的最大概率数字，与 $x\ne a_i$ 矛盾。

因此，对于所有满足 $x\ne a_i$ 的数字，都有：

$$
p_{i,x}\le\frac12
$$

如果某次对齐中至少存在 $30$ 个失配位置，那么该次对齐的答案满足：

$$
\operatorname{ans}_s
\le
\left(\frac12\right)^{30}
$$

而：

$$
\left(\frac12\right)^{30}
=
9.313225746\ldots\times 10^{-10}
<
10^{-9}
$$

题目允许绝对误差不超过 $10^{-9}$，所以此时直接输出 $0$ 即可。

因此，对于每个起点，我们最多只需要寻找前 $30$ 个失配位置。

---

## 使用 LCP 快速寻找失配位置

现在需要快速比较：

- 密码序列 $B$；
- 序列 $A$ 中从某个位置开始的子串。

将两个序列拼接起来：

$$
S=B+\{\text{分隔符}\}+A+\{\text{哨兵}\}
$$

原序列中的数字范围是 $[1,n]$，因此可以选择：

- 分隔符为 $n+1$；
- 哨兵为 $0$。

于是它们都不会与原序列中的数字冲突。

对拼接后的序列建立后缀数组，并根据 `height` 数组建立 RMQ，即可在 $O(1)$ 时间内查询任意两个后缀的最长公共前缀 LCP。

---

## 袋鼠跳

对于起点 $s$，从密码位置 $pos=0$ 开始：

1. 查询 $B[pos\ldots]$ 和 $A[s+pos\ldots]$ 的 LCP；
2. LCP 覆盖的部分完全相同，可以一次性跳过；
3. 如果还没有到达密码末尾，那么 LCP 后面的第一个位置就是失配位置；
4. 记录该位置，并从下一位继续；
5. 如果已经找到 $30$ 个失配位置，直接输出 $0$；
6. 如果到达密码末尾，说明已经找到了所有失配位置。

这种通过 LCP 跳过一整段相同部分的方法通常称为袋鼠跳，也称为 Kangaroo Method。

对于每个起点，最多执行 $30$ 次 LCP 查询。

---

## 计算失配少于 $30$ 时的答案

先假设每个位置都选择概率最大的数字。

对于起点 $s$，基础概率为：

$$
Q_s=\prod_{i=s}^{s+m-1}q_i
$$

如果直接计算概率乘积，很容易发生浮点数下溢，因此使用对数计算。

对上式取自然对数：

$$
\ln Q_s
=
\sum_{i=s}^{s+m-1}\ln q_i
$$

预处理前缀和：

$$
pre_i=\sum_{k=1}^{i}\ln q_k
$$

那么有：

$$
\ln Q_s=pre_{s+m-1}-pre_{s-1}
$$

这样就可以在 $O(1)$ 时间内得到一个区间内所有最大概率的乘积对数。

---

## 修正失配位置

考虑一个失配位置。

假设密码中的位置为 $j$，对应随机序列中的位置为：

$$
i=s+j-1
$$

基础概率使用的是：

$$
q_i=p_{i,a_i}
$$

但实际应该使用：

$$
p_{i,b_j}
$$

因此需要在基础概率上乘以：

$$
\frac{p_{i,b_j}}{q_i}
$$

在对数中，这一修正为：

$$
\ln\frac{p_{i,b_j}}{q_i}
$$

所以最终答案的对数为：

$$
\ln\operatorname{ans}_s
=
\sum_{i=s}^{s+m-1}\ln q_i
+
\sum_{\text{失配位置 }(i,j)}
\ln\frac{p_{i,b_j}}{q_i}
$$

如果某个失配位置要求的数字不在该位置的有效区间内，或者对应权值为 $0$，则答案直接为 $0$。

最后通过指数函数恢复答案：

$$
\operatorname{ans}_s
=
e^{\ln\operatorname{ans}_s}
$$

如果计算出的答案不超过 $10^{-9}$，也可以直接输出 $0$。

---

## 正确性证明

### 引理 1

对于任意位置 $i$ 和任意数字 $x\ne a_i$，都有：

$$
p_{i,x}\le\frac12
$$

#### 证明

假设存在 $x\ne a_i$，使得：

$$
p_{i,x}>\frac12
$$

由于所有概率之和为 $1$，其他数字的概率之和小于 $\frac12$，因此 $x$ 必然是唯一的最大概率数字。

这与 $x\ne a_i$ 矛盾。

所以：

$$
p_{i,x}\le\frac12
$$

引理得证。

---

### 引理 2

如果某次对齐中存在至少 $30$ 个失配位置，那么输出 $0$ 满足误差要求。

#### 证明

根据引理 1，每个失配位置对应的概率不超过 $\frac12$，其他位置的概率不超过 $1$，所以：

$$
\operatorname{ans}_s
\le
\left(\frac12\right)^{30}
<
10^{-9}
$$

输出 $0$ 时的绝对误差为：

$$
|\operatorname{ans}_s-0|
<
10^{-9}
$$

满足题目要求。

引理得证。

---

### 引理 3

袋鼠跳能够按顺序找到一个对齐中的前 $30$ 个失配位置，或者确定该对齐的失配数量少于 $30$。

#### 证明

每次 LCP 查询得到当前位置开始的最长相同段，因此这段范围内不存在失配位置。

如果跳过这段相同部分后还没有到达密码末尾，那么紧接着的位置必然不同，也就是当前尚未找到的第一个失配位置。

记录该位置并从下一位继续，就不会遗漏或重复任何失配位置。

因此，算法会按从左到右的顺序找到失配位置，直到找到 $30$ 个失配位置或者到达密码末尾。

引理得证。

---

### 引理 4

当失配数量少于 $30$ 时，修正公式计算出的概率等于真实答案。

#### 证明

基础概率为：

$$
Q_s=\prod_{i=s}^{s+m-1}q_i
$$

对于匹配位置，有：

$$
b_j=a_{s+j-1}
$$

所以该位置的实际概率就是 $q_{s+j-1}$，不需要修正。

对于失配位置，设其在随机序列中的位置为 $i$，基础概率错误地使用了 $q_i$。将基础概率乘以：

$$
\frac{p_{i,b_j}}{q_i}
$$

该位置的概率因子就变为：

$$
q_i\cdot\frac{p_{i,b_j}}{q_i}
=
p_{i,b_j}
$$

对所有失配位置进行修正后，每个位置的概率因子都与密码要求的实际概率相同，所以最终乘积等于真实答案。

引理得证。

---

### 定理

算法对每个起点输出的结果均满足题目要求。

#### 证明

对于任意起点：

- 如果失配数量不少于 $30$，根据引理 2，输出 $0$ 满足误差要求；
- 如果失配数量少于 $30$，根据引理 3，可以找出全部失配位置；再根据引理 4，修正公式得到的就是实际概率。

因此算法对所有起点均能得到满足误差要求的答案。

定理得证。

---

## 复杂度分析

设拼接后序列长度为：

$$
N=n+m+2
$$

使用倍增法建立后缀数组，并使用 ST 表维护 `height` 数组的区间最小值。

- 构造后缀数组的时间复杂度为 $O(N\log N)$；
- 构造 `height` 数组的时间复杂度为 $O(N)$；
- 构造 ST 表的时间复杂度为 $O(N\log N)$；
- 每个起点最多进行 $30$ 次 LCP 查询，总复杂度为 $O(30n)$；
- 每个起点最多修正 $29$ 个失配位置。

总时间复杂度为：

$$
O((n+m)\log(n+m)+30n)
$$

空间复杂度为：

$$
O((n+m)\log(n+m))
$$

---

## 参考代码

```cpp
#include<bits/stdc++.h>
using namespace std;
namespace MySpace{
    #define lowbit(x) (x&(-x))
    #define sqrt sqrtl
    using pii=pair<int,int>;
    #define whileu(p) while (p--)
    #define forl(a,b,c) for (auto a=b;a<=c;a=a+1)
    inline void read() {}
    template <typename T, typename... R>
    inline void read(T &x,R &... oth){
        x=0;T f=1;
        char c=getchar();
        while(c<'0' || c>'9') {
            if(c=='-') f=-1;
            c=getchar();
        }
        while(c>='0' && c<='9')
            x=(x<<1)+(x<<3)+(c&15),c=getchar();
        x*=f;
        read(oth...);
        return;
    }
    template<typename T>
    T qpow(T a,T n,T p){
        T res=1;a%=p;
        while (n){
            if (n&1) res=1ll*res*a%p;
            a=1ll*a*a%p;
            n>>=1;
        }
        return res;
    }
    template<typename T>
    T gcd(T a,T b){return (b>0?gcd(b,a%b):a);}
    template<typename T>
    T exgcd(T a,T b,T& x,T& y){
        if (b<=0ll){
            x=1ll,y=0ll;
            return a;
        }
        T d=exgcd(b,a%b,y,x);
        y-=(a/b)*x;
        return d;
    }
    template<typename T>
    T inv(T a,T p){
        if (a==1) return 1ll;
        T x,y;
        if (exgcd(a,p,x,y)!=1ll) return -1ll;
        else return (x+p)%p;
    }
}
using namespace MySpace;
#define int long long

using i32=int32_t;

struct SuffixArray{
    i32 n;
    vector<i32> s;
    vector<i32> sa,rk,height,lg;
    vector<vector<i32> > st;

    SuffixArray(){}

    SuffixArray(const vector<i32>& str){
        s=str;
        n=(i32)s.size();
        build_sa();
        build_height();
        build_st();
    }

    void build_sa(){
        vector<i32> cnt(max<i32>(n,1),0);
        vector<i32> c(n),p(n);

        i32 mx=0;
        for (auto x:s) mx=max(mx,x);

        cnt.assign(max<i32>(n,mx+1),0);

        for (auto x:s) cnt[x]++;
        for (i32 i=1;i<(i32)cnt.size();i++)
            cnt[i]+=cnt[i-1];

        for (i32 i=n-1;i>=0;i--)
            p[--cnt[s[i]]]=i;

        c[p[0]]=0;
        i32 classes=1;

        for (i32 i=1;i<n;i++){
            if (s[p[i]]!=s[p[i-1]])
                classes++;
            c[p[i]]=classes-1;
        }

        vector<i32> pn(n),cn(n);

        for (i32 h=0;(1LL<<h)<n;h++){
            i32 len=(i32)(1LL<<h);

            for (i32 i=0;i<n;i++){
                pn[i]=p[i]-len;
                if (pn[i]<0) pn[i]+=n;
            }

            cnt.assign(classes,0);

            for (i32 i=0;i<n;i++)
                cnt[c[pn[i]]]++;

            for (i32 i=1;i<classes;i++)
                cnt[i]+=cnt[i-1];

            for (i32 i=n-1;i>=0;i--)
                p[--cnt[c[pn[i]]]]=pn[i];

            cn[p[0]]=0;
            i32 new_classes=1;

            for (i32 i=1;i<n;i++){
                pair<i32,i32> now={
                    c[p[i]],
                    c[(p[i]+len)%n]
                };

                pair<i32,i32> pre={
                    c[p[i-1]],
                    c[(p[i-1]+len)%n]
                };

                if (now!=pre)
                    new_classes++;

                cn[p[i]]=new_classes-1;
            }

            c.swap(cn);
            classes=new_classes;
        }

        sa=p;
    }

    void build_height(){
        rk.assign(n,0);
        height.assign(n,0);

        for (i32 i=0;i<n;i++)
            rk[sa[i]]=i;

        i32 k=0;

        for (i32 i=0;i<n;i++){
            i32 r=rk[i];

            if (r==0){
                k=0;
                continue;
            }

            i32 j=sa[r-1];

            while(i+k<n && j+k<n && s[i+k]==s[j+k])
                k++;

            height[r]=k;

            if (k) k--;
        }
    }

    void build_st(){
        lg.assign(n+1,0);

        for (i32 i=2;i<=n;i++)
            lg[i]=lg[i>>1]+1;

        i32 K=lg[n]+1;

        st.assign(K,vector<i32>(n));
        st[0]=height;

        for (i32 k=1;k<K;k++){
            i32 len=(i32)(1LL<<k);
            i32 half=len>>1;

            for (i32 i=0;i+len<=n;i++)
                st[k][i]=min(
                    st[k-1][i],
                    st[k-1][i+half]
                );
        }
    }

    i32 query_min(i32 l,i32 r){
        if (l>r) return n;

        i32 k=lg[r-l+1];

        return min(
            st[k][l],
            st[k][r-(1LL<<k)+1]
        );
    }

    i32 lcp(i32 x,i32 y){
        if (x==y) return n-x;

        i32 rx=rk[x],ry=rk[y];

        if (rx>ry) swap(rx,ry);

        return query_min(rx+1,ry);
    }
};

const long double BASE=1000000000.0L;
const long double LIMIT=-logl(BASE);

signed main(){
    int T;
    read(T);

    for (int Case=1;Case<=T;Case++){
        int n,m;
        read(n,m);

        vector<i32> l(n),len(n);
        vector<array<i32,10> > w(n);
        vector<i32> a(n),mx(n);
        vector<long double> pre(n+1,0);

        for (int i=0;i<n;i++){
            int L,R;
            read(L,R);

            l[i]=(i32)L;
            len[i]=(i32)(R-L+1);

            i32 best_value=(i32)L;
            i32 best_weight=-1;

            for (int j=0;j<R-L+1;j++){
                int x;
                read(x);

                w[i][j]=(i32)x;

                if (w[i][j]>best_weight){
                    best_weight=w[i][j];
                    best_value=(i32)(L+j);
                }
            }

            for (int j=R-L+1;j<10;j++)
                w[i][j]=0;

            a[i]=best_value;
            mx[i]=best_weight;

            pre[i+1]=pre[i]+
                logl((long double)best_weight/BASE);
        }

        vector<i32> b(m);

        for (int i=0;i<m;i++){
            int x;
            read(x);
            b[i]=(i32)x;
        }

        vector<i32> str;
        str.reserve(n+m+2);

        for (auto x:b)
            str.push_back(x);

        str.push_back((i32)n+1);

        for (auto x:a)
            str.push_back(x);

        str.push_back(0);

        SuffixArray SA(str);

        printf("Case #%lld:\n",Case);

        i32 text_start=(i32)m+1;

        for (int s=0;s+m<=n;s++){
            i32 pos=0;
            i32 mismatch[30];
            i32 cnt=0;

            while(pos<m && cnt<30){
                i32 same=SA.lcp(
                    pos,
                    text_start+(i32)s+pos
                );

                same=min<i32>(same,(i32)m-pos);
                pos+=same;

                if (pos<m){
                    mismatch[cnt++]=pos;
                    pos++;
                }
            }

            if (cnt==30){
                printf("0.000000000000000\n");
                continue;
            }

            long double logans=pre[s+m]-pre[s];
            bool zero=false;

            for (i32 k=0;k<cnt;k++){
                i32 j=mismatch[k];
                i32 row=(i32)s+j;
                i32 value=b[j];

                if (value<l[row] ||
                    value>=l[row]+len[row]){
                    zero=true;
                    break;
                }

                i32 weight=w[row][value-l[row]];

                if (weight==0){
                    zero=true;
                    break;
                }

                logans+=logl(
                    (long double)weight/
                    (long double)mx[row]
                );
            }

            if (zero || logans<=LIMIT){
                printf("0.000000000000000\n");
            }
            else{
                long double ans=expl(logans);
                printf("%.15Lf\n",ans);
            }
        }
    }

    return 0;
}
```
