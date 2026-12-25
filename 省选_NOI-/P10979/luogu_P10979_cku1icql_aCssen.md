### Solution

设 $f_i$ 表示前 $i$ 个任务的最小费用。记 $T$ 为 $t$ 的前缀和，$S$ 为 $C$ 的前缀和。

那么我们有 $f_i=\min_{0 \le j<i} f_j+s(S_n-S_j)+T_i(S_i-S_j)$

含义是我们枚举一个 $j$，让 $(j,i]$ 这一段任务同一批执行，那么因为又多执行了一次，$(j,n]$ 中的任务完成时间**全部往后了 $s$ 时间**，提前计算这一部分导致答案的增量，也就是 $s(S_n-S_j)$。因为提前计算了 $s$ 的部分，所以后面就可以当做没有启动时间来计算。

考虑优化这个式子，先把无关的项拉出来，那么

$$f_i=sS_n+T_iS_i+\min_{0 \le j<i} f_j-sS_j-T_iS_j$$

显然只有后面的部分有用，因为存在 $i,j$ 有关的乘积项，考虑斜率优化。

考虑 $j_1<j_2$，且 $j_1$ 不劣于 $j_2$ 的条件是 $f_{j_1}-sS_{j_1}-T_iS_{j_1} \le f_{j_2}-sS_{j_2}-T_iS_{j_2}$

那么也就是 $f_{j_1}-sS_{j_1}-(f_{j_2}-sS_{j_2})  \le T_i(S_{j_1}-S_{j_2})$

记 $F(j)=f_j-sS_j$，那么就是

$F(j_1)-F(j_2) \le T_i(S_{j_1}-S_{j_2})$

注意 $j_1 <j_2$，$S$ 单调递增，那么 $S_{j_1}-S_{j_2}<0$

所以 $\frac{F(j_1)-F(j_2)}{S_{j_1}-S_{j_2}} \ge T_i$。如果满足这样的条件，那么选 $j_1$ 一定不会比选 $j_2$ 差。反之若不满足这个条件，那么 $j_1$ 一定不比 $j_2$ 好。

记 $slope(i,j)=\frac{F(j)-F(i)}{S_{j}-S_{i}}$。

那么考虑三个点 $l<mid<r$，若中间的点有用，那么必然满足 $slope(l,mid) \le T_i,slope(mid,r) \ge T_i$，也就是 $slope(l,mid) \le slope(mid,r)$，那就是说只有斜率单调递增的才是有用的，那么我们这样就有了一个下凸壳。用单调队列维护它，每次插入比较相邻个点的连线的斜率，比当前这组（即队尾与当前点）小的就删掉即可。

进行查询的时候，应该是先有一些连线斜率 $\le T_i$，这些连线的意思是选后面的点更优，同时因为 $T_i$ 单调，所以斜率超过 $T_i$ 的地方肯定是越来越靠后的，所以这些斜率 $\le T_i$ 的点可以直接删掉。找到第一个连线斜率 $\ge T_i$ 的点，它就是最优的。

注意开始时队列中已经有 $0$ 这个决策点。可能维护凸壳的过程的实现有些难以理解，建议结合代码理解。

有一个小地方就是，这个题直接 double 求斜率是可以过的，有的时候精度误差比较严重时建议将斜率的式子拆开进行比较，避免浮点数运算。
### Code
```cpp
#include<iostream>
#include<cstring>
#include<cstdio>
#define file(x) freopen(x".in","r",stdin);freopen(x".out","w",stdout);
using namespace std;
typedef long long ll;
namespace FastIO{
    template<typename T=int> T read(){
        T x=0;int f=1;char c=getchar();
        while(!isdigit(c)){if(c=='-') f=~f+1;c=getchar();}
        while(isdigit(c)){x=(x<<3)+(x<<1)+(c^48);c=getchar();}
        return x*f;
    }
    template<typename T> void write(T x){
        if(x<0){putchar('-');x=-x;}
        if(x>9) write(x/10);
        putchar(x%10+'0');
    }
    template<typename T> void Write(T x,char c='\n'){write(x);putchar(c);}
}
using namespace FastIO;
const int maxn=3e5+5;
int S[maxn],T[maxn],q[maxn],n,s;
ll f[maxn];
double F(int j){
    return f[j]-1.0*s*S[j];
}
double slope(int i,int j){
    return (F(j)-F(i))/(S[j]-S[i]);
}
int main(){
    n=read(),s=read();
    for(int i=1;i<=n;i++){
        T[i]=T[i-1]+read();
        S[i]=S[i-1]+read();
    }
    int head,tail;
    q[head=tail=1]=0;
    for(int i=1;i<=n;i++){
        while(head<tail&&slope(q[head],q[head+1])<=T[i]) head++;
        int j=q[head];f[i]=f[j]+1ll*s*(S[n]-S[j])+1ll*T[i]*(S[i]-S[j]);
        while(head<tail&&slope(q[tail-1],q[tail])>=slope(q[tail],i)) tail--;
        q[++tail]=i;
    }
    write(f[n]);
    return 0;
}
```
