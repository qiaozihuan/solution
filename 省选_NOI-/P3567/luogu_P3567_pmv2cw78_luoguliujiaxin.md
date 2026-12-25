对于本题的 [随机化算法](https://www.luogu.com.cn/article/sqyde4et)，令随机化次数阈值为 $B$，则判断正确的概率不低于 $(1-\frac{1}{2^B})^m$。为保证通过，可取 $B=30$，此时一次性通过全部测试点的概率约为 $95\%$。

然而，如果使用题解中 $O(\log n)$ 的 check 方式，总时间复杂度将达到 $O(Bn\log n)$，需要一定的优化才能通过。

下面给出**一种 $O(1)$ 的 check 方式**。


让我们考虑一下，是什么带来了原先 check 方式的 $\log$？

事实上，是**二分**。

为什么非得二分呢？

为了找到该数字**出现的次数**，**并与 $\lfloor\frac{len}{2}\rfloor$ 比较**。

等等，我们转换一下思路。

事实上，**我们不一定要知道它具体出现几次，只需要知道它是否出现了至少 $\lfloor\frac{len}{2}\rfloor$ 次**。

将询问离线，按右端点升序排序，并依次遍历。在右端点右移的过程中，我们仍旧将每个数字出现的位置塞进 vector。

由于我们按右端点遍历询问，当前在 vector 中的所有位置都在右端点(含)的左侧，只需判断最后 $\lfloor\frac{len}{2}\rfloor$ 个出现的位置是否在左端点(含)的右侧。

如果该数字倒数第 $\lfloor\frac{len}{2}\rfloor$ 次出现在左端点(含)的右侧，则说明在左端点(含)的右侧至少出现了 $\lfloor\frac{len}{2}\rfloor$ 次。否则说明出现不足 $\lfloor\frac{len}{2}\rfloor$ 次。

也就是：
```cpp
if(v[p][v[p].size()-(len>>1)-1]>=q[i].l) return p;
```


要注意总出现次数不足 $\lfloor\frac{len}{2}\rfloor$ 时的数组越界。

时间复杂度 $O(Bn)$。

PS：如果你选择一个好的随机数种子，$B$ 的范围还可进一步缩小，跑得飞快。
```cpp
#include <bits/stdc++.h>
using namespace std;
const int maxn=500005;
const int B=30;
mt19937 rnd(time(0));
int get(int p){return (rnd()%p+p)%p;}
int read(){
    int ret=0,f=1;char ch=getchar();
    while(!isdigit(ch)){if(ch=='-')f=-f;ch=getchar();}
    while( isdigit(ch)){ret=(ret<<3)+(ret<<1)+(ch&15);ch=getchar();}
    return ret*f;
}
int n,m;
int a[maxn];
struct ques{
    int l,r,id;
    bool operator<(const ques &B)const{return r<B.r;}
}q[maxn];
vector<int> v[maxn];
int ans[maxn];
int calc(int i){
    int len=q[i].r-q[i].l+1;
    for(int t=1;t<=B;++t){
        int p=a[get(len)+q[i].l];
        if(v[p].size()<=(len>>1)) continue;
        if(v[p][v[p].size()-(len>>1)-1]>=q[i].l) return p;
    }
    return 0;
}
int main(){
    n=read(),m=read();
    for(int i=1;i<=n;++i) a[i]=read();
    for(int i=1;i<=m;++i){
        q[i].l=read();
        q[i].r=read();
        q[i].id=i;
    }
    sort(q+1,q+m+1);
    int p=1;
    for(int i=1;i<=n;++i){
        v[a[i]].push_back(i);
        while(q[p].r==i){
            ans[q[p].id]=calc(p);
            p++;
        }
    }
    for(int i=1;i<=m;++i) printf("%d\n",ans[i]);
    return 0;
}
```
