# P10421 题解

好久没写点分治了，找了这道题当做模板题复习一遍吧。

## 思路

假设确定了一个点 $u$，我们可以把路径分成以下几类：

1. 简单路径经过点 $u$ 且 $u$ 不是其中一端。
2. 简单路径的一端位于 $u$。
3. 简单路径不经过点 $u$。

这三类答案加起来就是最终答案，发现第三种又可以找到另一个点 $u'$ 再次进行分治。

对于 $u$ 的每一个子树，我们求出子树中每一个点到 $u$ 的距离 $d$，把这些序列 $d$ 合并成一个序列 $arr$，求序列 $arr$ 中任意两数之和 $\le k$ 的答案数，也就是路径长度 $\le k$ 的答案数量，可以通过排序和双指针 $\mathcal{O}(n \log n)$ 求出。

发现求出的答案包括了以上的第一种和不合法的第三种，即简单路径不经过点 $u$ 但求的实际路径走到了点 $u$ 并绕回去，这个需要减掉，那么对于每一个子树的序列 $d$，同样这样求一次，求得的答案就是不合法的方案，减去即可。

对于第二种情况，在枚举每一个 $d$ 的时候统计以下即可。

每一次的 $n$ 为所用到的树的大小，我们只需要每一次分治的时候能把 $n$ 减半，那么时间复杂度可以做到 $\mathcal{O}(n \log^2 n)$，显然每一次取出树的重心作为点 $u$。

以上是点分治大概思路，这道题要统计的内容有所不同，多了一个下界限制，这一步很简单，分别求出不超过 $R$ 的答案以及不超过 $L-1$ 的答案，二者相间即可，而且本题的合法路径还要乘上其长度，只需简单修改代码中的细节即可，这里不做过多说明。

## 代码

```cpp
#define _graph(i,u) for (int i=h[u];~i;i=ne[i])
#define _rep(i,a,b) for (int i=(a);i<=(b);++i)

const int N=1000005;
const int M=2000005;

int n,L,R;
int e[M],ne[M],h[N],tot;
bool flag[N];
int d[N],arr[N],pre[N];

void add(int a,int b) {
    e[tot]=b,ne[tot]=h[a],h[a]=tot++;
}

int gsz(int u,int fa) {
    if (flag[u]) return 0;
    int sz=1;
    _graph(i,u) if (e[i]!=fa) sz+=gsz(e[i],u);
    return sz;
}

int gce(int u,int fa,int sz,int& ce) {
    if (flag[u]) return 0;
    int mx=0,s=1;
    _graph(i,u) if (e[i]!=fa) {
        int k=gce(e[i],u,sz,ce);
        s+=k;
        mx=max(mx,k);
    }
    mx=max(mx,sz-s);
    if (mx<=sz/2) ce=u;
    return s;
}

void gdis(int u,int fa,int dis,int& cnt) {
    if (flag[u]) return;
    d[++cnt]=dis;
    _graph(i,u) if (e[i]!=fa) gdis(e[i],u,dis+1,cnt);
}

int calc(int* arr,int n,int k) {
    int ans=0;
    sort(arr+1,arr+1+n);
    _rep(i,1,n) pre[i]=pre[i-1]+arr[i];
    int l=0,r=n;
    while (r>=1) {
        while (l+1<=r && arr[l+1]+arr[r]<=k) ++l;
        l=min(l,r-1);
        ans+=pre[l]+l*arr[r];
        r--;
    }
    return ans;
}

int solve(int u,int k) {
    if (flag[u]) return 0;
    gce(u,0,gsz(u,0),u);
    flag[u]=true;
    int ans=0,n=0;
    _graph(i,u) {
        int m=0; gdis(e[i],u,1,m);
        ans-=calc(d,m,k);
        _rep(j,1,m) {
            if (d[j]<=k) ans+=d[j];
            arr[++n]=d[j];
        }
    }
    ans+=calc(arr,n,k);
    _graph(i,u) ans+=solve(e[i],k);
    return ans;
}

i32 main() {
    memset(h,-1,sizeof(h));
    read(n),read(L),read(R);
    _rep(i,2,n) {
        int p;
        read(p);
        add(p,i),add(i,p);
    }
    int ansl=solve(1,L-1);
    memset(flag,0,sizeof(flag));
    int ansr=solve(1,R);
    write(ansr-ansl);
    return 0;
}
```
