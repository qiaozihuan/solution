一种自认为思路可能比较好想，但是代码复杂度比较高的做法。

# 题目大意

给定长度为 $n$ 的数组 A 和 B，构造一个 $n$ 行 $n$ 列的矩阵，其中第 $i$ 行第 $j$ 列的元素为 A 的第 $i$ 个元素与 B 的第 $j$ 个元素的乘积。

一个子矩阵的和 $S$ 定义为该子矩阵中所有格子值的总和。要求求出：若对于每一个非空子矩阵，求出其和，然后对所有和从大到小排序，排在第 $k$ 位的数字是多少。

若不同的子矩阵拥有相同的和，应当分开计算而不是算作一个。

# 思路

为了方便，同时与代码保持一致，因此我们令数组 A 和 B 都从 $1$ 开始标号。

显然对于一个横坐标范围为 $[x_1,x_2]$、纵坐标范围为 $[y_1,y_2]$ 的矩阵，有 $S_{x_1,y_1,x_2,y_2}=\displaystyle \sum_{i=x_1}^{x_2} \sum_{j=y_1}^{y_2} (a_i\times b_j)= \left( \sum_{i=x_1}^{x_2} a_i \right) \times \left( \sum_{j=y_1}^{y_2} b_j \right)$。

于是我们定义 $s_i=\displaystyle \sum_{j=1}^{i} a_j$，$t_i=\displaystyle \sum_{j=1}^{i} b_j$。所以可以得到 $S_{x_1,y_1,x_2,y_2}=(s_{x_2}-s_{x_1-1}) \times (t_{y_2}-t_{y_1-1})$。

现在开始考虑如何求出第 $k$ 大的值。

首先最暴力的就是直接进行 $O(n^4)$ 的枚举，然后排序比较。

接着考虑怎么优化一下。由于 $S$ 同时与两个维度相关，因此考虑固定其中一个维度。不妨固定横坐标 $[x_1,x_2]$ 不变，显然当 $\displaystyle \left( \sum_{i=x_1}^{x_2} a_i \right)\ge 0$ 时 $S$ 随 $\displaystyle \left( \sum_{j=y_1}^{y_2} b_j \right)$ 增大而增大，$\displaystyle \left( \sum_{i=x_1}^{x_2} a_i \right)<0$ 时 $S$ 随 $\displaystyle \left( \sum_{j=y_1}^{y_2} b_j \right)$ 增大而缩小。

因此可以考虑先暴力求出 A 和 B 每一个非空区间的和，然后考虑利用类似**归并排序**的方法从大到小分别取出排名从 $1$ 到 $k$ 的每一个 $S$：

先将 B 的所有区间按照和排序得到序列 $V$。那么对于 A 中的每一个区间 $[x_1,x_2]$，它所对应的所有 $S=(s_{x_2}-s_{x_1})\times V_i$ 可以通过一个指向 $V$ 的指针从大到小地取出。因此对于区间 $[x_1,x_2]$，能够维护当前还未取到的、最大的 $S_{x_1,y_1,x_2,y_2}$。

那么考虑把这 $\frac{n(n+1)}{2}$ 个 $S$ 放入优先队列中。

这样每次取出队头，再将队头对应的 A 中的区间所对应的当前还未取到的、最大的 $S$ 放入优先队列中即可（也就是将指向 $V$。

这样做复杂度为 $O(n^2+n^2 \log n+k\log{n})$。因为 $n^2$ 与 $n$ 在取 $\log$ 时是同阶的。

核心代码差不多是这样的：

:::info[Code]
```
long long v[1000006];
int cnt;
long long dt[1000005];
int ps[1000005];
priority_queue<pair<long long,int> > q;
int main(){
    cnt=0; // 计算 B 每一个区间的和。
    for(int i=1;i<=n;i++){
        for(int j=i;j<=n;j++){
            v[++cnt]=sub[j]-sub[i-1];
        }
    }
    sort(v+1,v+cnt+1,[](long long x,long long y)->bool {
        return x>y;
    });
    
    int cnt2=0;
    while(!q.empty()) q.pop();
    for(int i=1;i<=n;i++){
        for(int j=i;j<=n;j++){ // 计算 A 的每一个区间的和，同时将每一个区间所对应的最大的 S 加入单调队列 q。
            cnt2++;
            dt[cnt2]=sua[j]-sua[i-1];
            if(dt[cnt2]>0) ps[cnt2]=1;
            else ps[cnt2]=cnt;
            q.emplace(dt[cnt2]*v[ps[cnt2]],cnt2);
        }
    }
    long long ans=0;
    for(int i=1;i<=k;i++){ // 进行归并
        auto tp=q.top();
        q.pop();
        ans=tp.first;
        int h=tp.second;
        if(dt[h]>0) ps[h]++;
        else ps[h]--;
        if(ps[h]>=1&&ps[h]<=cnt) q.emplace(dt[h]*v[ps[h]],h);
    }
    
    putchar('C');putchar('a');putchar('s');putchar('e');putchar(' ');
    putchar('#');putint(++cssc);putchar(':');putchar(' ');
    putint(ans);putchar('\n');
    return 0;
}
```
:::

实际上我们发现当 $n$ 足够大时，$n^2$ 是远大于 $k$ 的，因此实际上没有必要计算所有的区间，只需要考虑和最大的 $k$ 个区间，以及和最小的 $k$ 个区间就可以了（因为两个负数相乘会变成正数）。

怎么求出呢？考虑使用与求第 $k$ 大子矩阵极其类似的方法：对于数组 A，固定右端点 $s_{x_2}$，再将所有左端点 $x_1$ 按照前缀和 $s$ 排序后得到序列 $G$，同样使用归并排序解决。

不过此时为了保证合法性，要求右端点的位置一定大于等于左端点，此时对于队头而言，为了找出次大值，若通过直接移动指向 $G$ 的指针，直至满足右端点 $x_2$ 位置大于等于左端点 $x_1$ 位置，会有可能被卡至 $O(n^2)$。

这个指针移动的过程实际上是在 $G$ 中找从当前指针所指向的位置出发的第一个小于 $x_2$ 的 $x_1$。于是可以考虑使用 RMQ + 二分位置的方法解决。由于总共取出的队头是 $O(k)$ 级别的，所以这个移动的复杂度不会超过 $O(k\log n)$。

B 数组同理。

最后对前面分别得到的 A 和 B 的区间进行前文的归并即可。

这样做时间复杂度 $O(n\log n + k\log n)$。

为了方便实现，当 $n$ 足够小，以至于总共的区间数量都达不到 $2\times k$ 时，直接使用前文枚举每个区间的写法即可。

虽然说代码实现可能比较长，但是大部分内容都是比较类似的，而且实测速度也比较快，洛谷上评测总时间大概在 1.5s 左右。

:::info[Code]
~~实现得比较丑，长达 10k，求轻喷。~~

```
#include<bits/stdc++.h>
using namespace std;
int t,n,k;
int a[100005],b[100005];
int cssc=0;
long long sua[100005],sub[100005];


void putint(long long x){
    if(x<0){
        putchar('-');
        putint(-x);
        return;
    }
    if(x<10){
        putchar(x+'0');
        return;
    }
    putint(x/10);
    putchar(x%10+'0');
}

// 暴力部分
namespace subtask1{

    long long v[1000006];
    int cnt;
    long long dt[1000005];
    int ps[1000005];
    priority_queue<pair<long long,int> > q;

    void main(){
        cnt=0;
        for(int i=1;i<=n;i++){
            for(int j=i;j<=n;j++){
                v[++cnt]=sub[j]-sub[i-1];
            }
        }
        sort(v+1,v+cnt+1,[](long long x,long long y)->bool {
            return x>y;
        });
        int cnt2=0;
        while(!q.empty()) q.pop();
        for(int i=1;i<=n;i++){
            for(int j=i;j<=n;j++){
                cnt2++;
                dt[cnt2]=sua[j]-sua[i-1];
                if(dt[cnt2]>0) ps[cnt2]=1;
                else ps[cnt2]=cnt;
                q.emplace(dt[cnt2]*v[ps[cnt2]],cnt2);
            }
        }
        long long ans=0;
        for(int i=1;i<=k;i++){
            auto tp=q.top();
            q.pop();
            ans=tp.first;
            int h=tp.second;
            if(dt[h]>0) ps[h]++;
            else ps[h]--;
            if(ps[h]>=1&&ps[h]<=cnt) q.emplace(dt[h]*v[ps[h]],h);
        }
        putchar('C');putchar('a');putchar('s');putchar('e');putchar(' ');putchar('#');putint(++cssc);putchar(':');putchar(' ');
        putint(ans);putchar('\n');
    }
}

// 优化部分
int lg[100005];
namespace subtask2{
    long long v[200006];
    int cnt;
    int g[200005];
    long long dt[200005];
    int ps[200005];
    
    int f[100005][19];
    int mni(int l,int r){
        return min(f[l][lg[r-l+1]],f[r-(1<<lg[r-l+1])+1][lg[r-l+1]]);
    }

    priority_queue<pair<long long,int> > q;
    void main(){
        // 初始化
        g[0]=0;
        for(int i=1;i<=n;i++){
            g[i]=i;
        }
        sort(g,g+n+1,[](int x,int y)->bool {
            if(sua[x]!=sua[y])return sua[x]>sua[y];
            return x<y;
        });


        // 求 A 中最大的 k 个区间
        for(int i=0;i<=n;i++){
            f[i][0]=g[i];
        }
        for(int i=1;i<=lg[n+1];i++){
            for(int j=0;j+(1<<i)-1<=n;j++){
                f[j][i]=min(f[j][i-1],f[j+(1<<i-1)][i-1]);
            }
        }

        while(!q.empty()) q.pop();
        int l,r,tr,tl;
        for(int i=0;i<=n;i++){
            ps[i]=n;
            if(ps[i]>=0&&g[ps[i]]>=g[i]){
                l=0;
                r=ps[i]-1;
                tr=ps[i];
                ps[i]=-1;
                while(l<=r){
                    int mid=l+r>>1;
                    if(mni(mid,tr)<g[i]){
                        ps[i]=mid;
                        l=mid+1;
                    }
                    else{
                        r=mid-1;
                    }
                }
            }
            if(ps[i]>=0) q.emplace(sua[g[i]]-sua[g[ps[i]]],i);
        }
        for(int i=1;i<=k;i++){
            auto t=q.top();
            q.pop();
            dt[i]=t.first;
            int h=t.second;
            ps[h]--;
            if(ps[h]>=0&&g[ps[h]]>=g[h]){
                l=0;
                r=ps[h]-1;
                tr=ps[h];
                ps[h]=-1;
                while(l<=r){
                    int mid=l+r>>1;
                    if(mni(mid,tr)<g[h]){
                        ps[h]=mid;
                        l=mid+1;
                    }
                    else{
                        r=mid-1;
                    }
                }
            }
            if(ps[h]>=0) q.emplace(sua[g[h]]-sua[g[ps[h]]],h);
        }


        // 求 A 中最小的 k 个区间
        while(!q.empty()) q.pop();
        for(int i=0;i<=n;i++){
            ps[i]=0;
            if(ps[i]<=n&&g[ps[i]]>=g[i]){
                l=ps[i]+1;
                tl=ps[i];
                ps[i]=n+1;
                r=n;
                while(l<=r){
                    int mid=l+r>>1;
                    if(mni(tl,mid)<g[i]){
                        ps[i]=mid;
                        r=mid-1;
                    }
                    else{
                        l=mid+1;
                    }
                }
            }
            if(ps[i]<=n) q.emplace(-sua[g[i]]+sua[g[ps[i]]],i);
        }
        for(int i=1;i<=k;i++){
            auto t=q.top();
            q.pop();
            dt[k+k-i+1]=-t.first;
            int h=t.second;
            ps[h]++;
            if(ps[h]<=n&&g[ps[h]]>=g[h]){
                l=ps[h]+1;
                tl=ps[h];
                r=n;
                ps[h]=n+1;
                while(l<=r){
                    int mid=l+r>>1;
                    if(mni(tl,mid)<g[h]){
                        ps[h]=mid;
                        r=mid-1;
                    }
                    else{
                        l=mid+1;
                    }
                }
            }
            if(ps[h]<=n) q.emplace(-sua[g[h]]+sua[g[ps[h]]],h);
        }
        

        // 初始化
        g[0]=0;
        for(int i=1;i<=n;i++){
            g[i]=i;
        }
        sort(g,g+n+1,[](int x,int y)->bool {
            if(sub[x]!=sub[y])return sub[x]>sub[y];
            return x<y;
        });


        // 求 B 中最大的 k 个区间
        for(int i=0;i<=n;i++){
            f[i][0]=g[i];
        }
        for(int i=1;i<=lg[n+1];i++){
            for(int j=0;j+(1<<i)-1<=n;j++){
                f[j][i]=min(f[j][i-1],f[j+(1<<i-1)][i-1]);
            }
        }

        while(!q.empty()) q.pop();
        for(int i=0;i<=n;i++){
            ps[i]=n;
            if(ps[i]>=0&&g[ps[i]]>=g[i]){
                l=0;
                r=ps[i]-1;
                tr=ps[i];
                ps[i]=-1;
                while(l<=r){
                    int mid=l+r>>1;
                    if(mni(mid,tr)<g[i]){
                        ps[i]=mid;
                        l=mid+1;
                    }
                    else{
                        r=mid-1;
                    }
                }
            }
            if(ps[i]>=0) q.emplace(sub[g[i]]-sub[g[ps[i]]],i);
        }
        for(int i=1;i<=k;i++){
            auto t=q.top();
            q.pop();
            v[i]=t.first;
            int h=t.second;
            ps[h]--;
            if(ps[h]>=0&&g[ps[h]]>=g[h]){
                l=0;
                r=ps[h]-1;
                tr=ps[h];
                ps[h]=-1;
                while(l<=r){
                    int mid=l+r>>1;
                    if(mni(mid,tr)<g[h]){
                        ps[h]=mid;
                        l=mid+1;
                    }
                    else{
                        r=mid-1;
                    }
                }
            }
            if(ps[h]>=0) q.emplace(sub[g[h]]-sub[g[ps[h]]],h);
        }


        // 求 B 中最小的 k 个区间
        while(!q.empty()) q.pop();
        for(int i=0;i<=n;i++){
            ps[i]=0;
            if(ps[i]<=n&&g[ps[i]]>=g[i]){
                l=ps[i]+1;
                tl=ps[i];
                ps[i]=n+1;
                r=n;
                while(l<=r){
                    int mid=l+r>>1;
                    if(mni(tl,mid)<g[i]){
                        ps[i]=mid;
                        r=mid-1;
                    }
                    else{
                        l=mid+1;
                    }
                }
            }
            if(ps[i]<=n) q.emplace(-sub[g[i]]+sub[g[ps[i]]],i);
        }
        for(int i=1;i<=k;i++){
            auto t=q.top();
            q.pop();
            v[k+k-i+1]=-t.first;
            int h=t.second;
            ps[h]++;
            if(ps[h]<=n&&g[ps[h]]>=g[h]){
                l=ps[h]+1;
                tl=ps[h];
                r=n;
                ps[h]=n+1;
                while(l<=r){
                    int mid=l+r>>1;
                    if(mni(tl,mid)<g[h]){
                        ps[h]=mid;
                        r=mid-1;
                    }
                    else{
                        l=mid+1;
                    }
                }
            }
            if(ps[h]<=n) q.emplace(-sub[g[h]]+sub[g[ps[h]]],h);
        }


        // 进行归并
        while(!q.empty()) q.pop();
        for(int i=1;i<=k*2;i++){
            if(dt[i]>0) ps[i]=1;
            else ps[i]=k*2;
            q.emplace(dt[i]*v[ps[i]],i);
        }
        long long ans=0;
        for(int i=1;i<=k;i++){
            auto tp=q.top();
            q.pop();
            ans=tp.first;
            int h=tp.second;
            if(dt[h]>0) ps[h]++;
            else ps[h]--;
            if(ps[h]>=1&&ps[h]<=k*2) q.emplace(dt[h]*v[ps[h]],h);
        }
        putchar('C');putchar('a');putchar('s');putchar('e');putchar(' ');
        putchar('#');putint(++cssc);putchar(':');putchar(' ');
        putint(ans);putchar('\n');
    }
}


int main(){
    scanf("%d",&t);
    lg[1]=0;
    for(int i=2;i<=100001;i++) lg[i]=lg[i/2]+1;
    while(t--){
        int d,c,e1,e2,f;
        scanf("%d%d%d%d%d%d%d%d%d",&n,&k,&a[1],&b[1],&c,&d,&e1,&e2,&f);
        int x,y,r,s;
        x=a[1];y=b[1];r=0;s=0;
        sua[0]=sub[0]=0;
        sua[1]=a[1];
        sub[1]=b[1];
        for(int i=2;i<=n;i++){
            int tx=x,ty=y,tr=r,ts=s;
            x=(c*tx+d*ty+e1)%f;
            y=(d*tx+c*ty+e2)%f;
            r=(c*tr+d*ts+e1)%2;
            s=(d*tr+c*ts+e2)%2;
            if(r) a[i]=-x;
            else a[i]=x;
            if(s) b[i]=-y;
            else b[i]=y;
            sua[i]=sua[i-1]+a[i];
            sub[i]=sub[i-1]+b[i];
        }
        if(1ll*n*(n+1)<=4ll*k){
            subtask1::main();
        }
        else{
            subtask2::main();
        }
    }
    return 0;
}
```
:::
