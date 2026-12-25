### 题意: 
给定 $n$，$T$，以及两个实数序列 $a_{1\dots n}$，$b_{1\dots n}$。

你可以任意设定 $4$ 个非负实数 $A_1,B_1,A_2,B_2$ 以及一个整数 $k \in [0,n]$，使得他们满足 $T=A_1+B_1=A_2+B_2$。求如下式子的最小值：


$$\sum_{i=1}^{k}\max(A_1\times a_i, B_1 \times b_i) + \sum_{i=k+1}^{n}\max(A_2\times a_i, B_2 \times b_i)$$

### 做法:
- 首先明显的是我们可以把 $B$ 写作 $T-A$，此时变量由两个变为一个。
- 套路的，我们可以把 $\max(A\times a_i, (T-A) \times b_i)$ 拆成两个部分算贡献。当 $A \times a_i \le (T-A)\times{b_i}$ 时，前半部分贡献，否则后半部分贡献。
- 进一步的拆解式子，发现上述条件可以写为 $T \times \frac{b_i}{a_i + b_i} \le A$。此时我们知道如果 $\frac{b_i}{a_i + b_i}$ 有序，则我们的序列存在单调性，把满足前面要求的放入集合 $U$，另一个放入集合 $V$。
- 当 $A=x$ 时，则有答案为 $$ \sum_{i \in U} a_i \times A + \sum_{i \in V} b_i \times (T - A)$$。进一步拆解，那么可以写成 $$ ( \sum_{i \in U} a_i - \sum_{i \in V} b_i) \times A + (\sum_{i \in V} b_i) \times T $$
- 根据上述定义，我们可以得知 $(\sum_{i \in V} b_i)$ 随 $x$ 增加单调不升。并且 $( \sum_{i \in U} a_i - \sum_{i \in V} b_i) \times A $ 单调不讲，$A$ 单调上升。所以此时一次函数的斜率不断增大，截距不断减小，那么此时我们可以得知实际上答案可以被看成若干个动态的一次函数相拼接起来。在断点把其归为哪一边都是等价的，于是函数之间无间隙。
- 根据上述规则我们发现图像是一个下凸函数，并且极值在某个一次函数端点。于是我们只需要支持动态插点，动态前缀和，树状数组可以轻松解决，之后再用三分找到极值点就做完了，三分根据可差分性用二分实现。复杂度$O(n \log^2 n)$，可以通过。
```cpp
#include<bits/stdc++.h>
using namespace std;
const int MAXN=2e5+10;
double a[MAXN],b[MAXN],c[MAXN],d[MAXN],T;
int m,n,id[MAXN];
struct BIT{
    double t[MAXN];
    int lowbit(int x){
        return x&-x;
    }
    void add(int x,double y){
        for(int i=x;i<=m;i+=lowbit(i)) t[i]+=y; 
    }
    double sum(int x){
        double res=0;
        for(int i=x;i;i-=lowbit(i)) res+=t[i];
        return res;
    } 
    void clear(){
        for(int i=1;i<=m;i++) t[i]=0;
    }
}bit1;
struct Bit{
    double t[MAXN];
    int lowbit(int x){
        return x&-x;
    }
    void add(int x,double y){
        for(int i=x;i;i-=lowbit(i)) t[i]+=y; 
    }
    double sum(int x){
        double res=0;
        for(int i=x;i<=m;i+=lowbit(i)) res+=t[i];
        return res;
    } 
    void clear(){
        for(int i=1;i<=m;i++) t[i]=0;
    }
}bit2;
double qry(int x){
    double A=T*d[x];
    return A*bit1.sum(x)+(T-A)*bit2.sum(x+1);  
}
double f[MAXN],g[MAXN];
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(NULL),cout.tie(NULL);
    cin>>n>>T;
    for(int i=1;i<=n;i++) cin>>a[i]>>b[i],c[i]=1.00*b[i]/(a[i]+b[i]),d[i]=c[i];
    sort(d+1,d+1+n);m=unique(d+1,d+1+n)-d-1;
    for(int i=1;i<=n;i++) id[i]=lower_bound(d+1,d+1+m,c[i])-d;    
    for(int i=1;i<=n;i++){
        bit1.add(id[i],a[i]);bit2.add(id[i],b[i]);
        int l=1,r=m;
        while(l<r){
            int mid=l+r>>1;
            double s1=qry(mid),s2=qry(mid+1);
            if(s1>s2) l=mid+1;
            else r=mid;
        }f[i]=qry(l);
    }bit1.clear();bit2.clear();
    for(int i=n;i>=1;i--){
        bit1.add(id[i],a[i]);bit2.add(id[i],b[i]);
        int l=1,r=m;
        while(l<r){
            int mid=l+r>>1;
            double s1=qry(mid),s2=qry(mid+1);
            if(s1>s2) l=mid+1;
            else r=mid;
        }g[i]=qry(l);
    }double ans=2e9;
    for(int i=1;i<=n;i++) ans=min(ans,f[i]+g[i+1]);
    cout<<fixed<<setprecision(2)<<ans; 
    return 0;
}
```
