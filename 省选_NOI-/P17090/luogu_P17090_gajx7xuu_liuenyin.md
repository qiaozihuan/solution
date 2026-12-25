出题人题解，就是因为这个做法缩小了时限，导致卡常卡常，在此道歉。

## 观察

先看队首 $f$ 的变化。只有 $x > f$ 时 $f$ 才会被替换成 $x$，所以 $f$ 单调不降，始终等于已处理前缀的最大值。因此位置 $i$（$i>l$）走第一条分支当且仅当 $a_i$ 是 $a[l..i]$ 的严格最大值，我们把这样的位置叫**前缀最大值位置**，记这些位置的集合为 $Q$。

再看队尾 $b$。注意三条分支对队尾的影响：

- 第一条（$x>f$）：弹出队首，$x$ 压入**队首**，**队尾不变**。
- 第二条（$x>b$）：弹出队尾，$x$ 压入**队尾**，$b$ 变为 $x$。
- 第三条（$x\le b$ 且 $x\le f$）：$x$ 压入**队尾**，$b$ 变为 $x$，长度 $+1$。

关键：**第一条分支（即 $Q$ 位置）不改变队尾**。所以队尾只由非 $Q$ 元素决定。

设非 $Q$ 元素按原序排列为 $y_1,y_2,\dots,y_m$。处理 $y_i$ 时的队尾就是 $y_{i-1}$（$y_1$ 的队尾是 $a_l$，下面单独讨论）。于是：

- $y_i > y_{i-1}$：走第二条分支，长度不变。
- $y_i \le y_{i-1}$：走第三条分支，长度 $+1$。

对于 $y_1$：此时队尾是 $a_l$。而 $y_1$ 不是前缀最大值，所以 $y_1 \le \max(a[l..j]) = f$（$j$ 是 $y_1$ 的位置）。这时 $b = a_l$ 或 $b$ 仍是 $a_l$（中间只经过 $Q$ 元素，不改变队尾），所以 $y_1$ 和"$a_l$ 作为虚拟的 $y_0$"的比较决定它走哪条分支，逻辑和后续元素完全一致。

综上，长度 $= 1 +$ 非 $Q$ 序列中非上升相邻对的数量 $= 1 + m - |\{i \mid y_i < y_{i+1}\}|$。

$(l, r]$ 中前缀最大值个数记为 $\text{cnt}_Q$，则 $m = (r-l) - \text{cnt}_Q$，得到

$$ \text{ans} = 1 + (r-l) - \text{cnt}_Q - \text{上升对数} $$

其中"上升对数"指非 $Q$ 序列 $y$ 中相邻严格上升的对数。

## 实现

$\text{cnt}_Q$ 和上升对数都依赖于左端点 $l$（因为前缀最大值是相对 $l$ 而言的），所以我们从右往左扫 $l$，用单调栈维护当前的前缀最大值集合。

$l$ 左移一位时，$a[l]$ 入栈，栈顶所有 $\le a[l]$ 的元素被弹出——它们从 $Q$ 变成了非 $Q$（"降级"）。离线把询问挂在左端点上即可。

需要维护三个树状数组：

- `S`：标记哪些位置是前缀最大值，支持区间计数 $\text{cnt}_Q$。
- `Y`：标记哪些位置是非 $Q$ 元素，支持树状数组上二分找前驱后继。
- `asc`：维护上升对。约定若 $(y_i, y_{i+1})$ 是上升对，就在 $y_{i+1}$ 的位置打标记。

当位置 $x$ 从 $Q$ 降级为非 $Q$ 时：

1. `S` 中删除 $x$。
2. 在 `Y` 中找到 $x$ 的前驱 $pred$ 和后继 $succ$。
3. 若 $(pred, succ)$ 原本是上升对，删掉（在 $succ$ 处 $-1$）。
4. 检查 $(pred, x)$ 和 $(x, succ)$ 是否是上升对，是就加上。
5. 把 $x$ 加入 `Y`。

查询时 $\text{cnt}_Q = \texttt{S.query}(r) - \texttt{S.query}(l)$，上升对数同理。注意 $l$ 本身一定在 $Q$ 里，减去 $\texttt{S.query}(l)$ 正好把 $l$ 排除。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5e5+5;

int n,q;
int a[N],ans[N];
struct BIT{
    int t[N],n;
    void init(int _n){
        n=_n;
        memset(t,0,sizeof t);
    }
    void add(int i,int d){
        for(;i<=n;i+=(i&-i))
            t[i]+=d;
    }
    int query(int i){
        int s=0;
        for(;i>0;i-=(i&-i))
            s+=t[i];
        return s;
    }
    int kth(int k){
        int pos=0;
        for(int i=20;i>=0;i--){
            int nxt=pos+(1<<i);
            if(nxt<=n and t[nxt]<k){
                k-=t[nxt];
                pos=nxt;
            }
        }
        return pos+1;
    }
} S,Y,asc;

int findpred(int x){
    int k=Y.query(x-1);
    if(k==0) return 0;
    return Y.kth(k);
}
int findsucc(int x){
    int k=Y.query(x);
    if(k==Y.query(Y.n)) return Y.n+1;
    return Y.kth(k+1);
}

int head[N],nxt[N],qr[N],qid[N],tot;
void addquery(int l,int r,int id){
    ++tot;
    qr[tot]=r; qid[tot]=id;
    nxt[tot]=head[l]; head[l]=tot;
}

int stk[N],top;

int main(){
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    cin>>n>>q;
    for(int i=1;i<=n;i++) cin>>a[i];
    for(int i=1;i<=q;i++){
        int l,r;
        cin>>l>>r;
        addquery(l,r,i);
    }
    S.init(n);Y.init(n);asc.init(n);
    for(int l=n;l>=1;l--){
        while(top>0 and a[stk[top]]<=a[l]){
            int x=stk[top--];
            S.add(x,-1);
            int p=findpred(x),s=findsucc(x);
            if(s<=n and p>=1 and a[p]<a[s])asc.add(s,-1);
            if(p>=1 and a[p]<a[x])asc.add(x,1);
            if(s<=n and a[x]<a[s])asc.add(s,1);
            Y.add(x,1);
        }
        stk[++top]=l;
        S.add(l,1);
        for(int j=head[l];j;j=nxt[j]){
            int r=qr[j],id=qid[j];
            int cntQ=S.query(r)-S.query(l);
            int ac=asc.query(r)-asc.query(l);
            ans[id]=1+(r-l)-cntQ-ac;
        }
    }

    for(int i=1;i<=q;i++)
        cout<<ans[i]<<'\n';
    return 0;
}
```

时间复杂度 $O((n+q)\log n)$。

本题解在写作完成后使用 DeepSeek 进行了润色。
