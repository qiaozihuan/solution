~~这道题赛时写了 2h，还以为能评紫，哭死~~

### 题意分析

维护一个差分数组 $d$，满足 $d_i=A_{i+1}-A_i$，容易发现 $d$ 数组初值均为 1。

对于一次“fnrry”修改，分为两类讨论。
- 若枚举的数 $i$ 满足 $d_{i-1}=-1$，所以对于 $\forall i\in[i,n]$，$d_i$ 均 $+2$，则对于 $\forall i\in[i,n]$，$d_i$ 均不变，而 $d_{i-1}$ 则 $+2$ 变为 $1$。
- 若枚举的数 $i$ 满足 $d_{i-1}=1$，所以对于 $\forall i\in[i,n]$，$d_i$ 均 $-2$，则对于 $\forall i\in[i,n]$，$d_i$ 均不变，而 $d_{i-1}$ 则 $-2$ 变为 $-1$。

所以修改操作等价于将差分数组在 $[l-1,r-1]$ 上的所有值取相反数。

对于一次“frury”查询，记 $x_i=b_i-a_i$，则 $|x_i|=k$，且要求 $|b_{i+1}-b_i|=1$。

1. $k=0$

   此时 $b_i=a_i$，只有一种方案，答案为 $1$。
2. $k \ge 2$

   此时 $x_i\in\{+k,-k\}$，则容易由定义中得出 
$$b_{i+1}-b_i = d_i + (x_{i+1}-x_i).$$

- 若 $x_i = x_{i+1}$，则差值为 $d_i$，绝对值恒为 $1$，易知序列合法。
- 若 $x_i \neq x_{i+1}$，则 $x_{i+1}-x_i = \pm 2k$。由 $k\ge 2$ 知 $|\pm 2k| \ge 4$，从而  
  $$|d_i \pm 2k| \ge |\pm 2k| - |d_i| \ge 4-1=3 >1,$$  
  不可能等于 $1$，不合法。
  因此所有 $x_i$ 必须全部相等，只有全取 $+k$ 或全取 $-k$ 两种方案，答案为 $2$。
  
3. $k=1$，此时 $x_i \in \{+1,-1\}$。
  
   则可以差分约束为：
   $$|d_i + (x_{i+1}-x_i)| = 1.$$

   将 $x_i=1$ 看作状态 $0$，$x_i=-1$ 看作状态 $1$。分析 $d_i$ 的两种情况可得到转移矩阵：
  - 若 $d_i = 1$：允许状态 $0\to0,\ 0\to1,\ 1\to1$，不允许 $1\to0$。矩阵  
    $$M_+ = \begin{pmatrix}1 & 1\\0 & 1\end{pmatrix}.$$
  - 若 $d_i = -1$，则同理可得
    $$M_- = \begin{pmatrix}1 & 0\\1 & 1\end{pmatrix}.$$
  
  由题意易得查询区间对应的差分数组为 $d_l, d_{l+1}, \dots, d_{r-1}$。若 $l=r$ 则没有差分数组，容易得到答案为 $2$（两种起始状态）。否则，所有合法方案数等于矩阵乘积  
  $$P = M_{d_l} \cdot M_{d_{l+1}} \cdots M_{d_{r-1}}$$ 
  的四个元素之和：$\text{res}=P_{00}+P_{01}+P_{10}+P_{11}$。

### 算法选择
  
  那么本题就可以用线段树……了吗？~~的确的，但我当时思路认为线段树会爆空间，忘了可以动态开点。~~
  
  平衡树的做法让点的个数在每次操作时，只以 $O(1)$ 的速率增加，这是好处，~~但是也没有其他好处了。~~

  那么本题做法就比较简单了，矩阵合并+区间翻转，可以在 $O(\log n)$ 的复杂度内做完。当然的，这会使代码很屎，赛时拿下倒数第二最优解。

  ```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long 
mt19937 rd(time(nullptr));
const int N=2e6+6,mod=19990721;
struct Matrix {
    int a,b,c,d;
    Matrix(int a_=1,int b_=0,int c_=0,int d_=1) {
        a=(a_%mod+mod)%mod;
        b=(b_%mod+mod)%mod;
        c=(c_%mod+mod)%mod;
        d=(d_%mod+mod)%mod;
    }
};
Matrix mul(const Matrix &A, const Matrix &B) {
    return Matrix(
        (1ll*A.a*B.a+1ll*A.b*B.c)%mod,
        (1ll*A.a*B.b+1ll*A.b*B.d)%mod,
        (1ll*A.c*B.a+1ll*A.d*B.c)%mod,
        (1ll*A.c*B.b+1ll*A.d*B.d)%mod
    );
}
Matrix calc (Matrix x) {
    return Matrix(x.d,x.c,x.b,x.a);
}
Matrix get (int val,int len) {
    int l=len%mod;
    if (val==1) return Matrix(1,0,l,1);
    else return Matrix(1,l,0,1);
}
//定义矩阵相关运算
/*
ls,rs左右子节点
val当前节点颜色
len当前节点大小
sz当前整棵子树大小
lv整棵子树最左端颜色
rv整棵子树最右端颜色
ll最左端颜色连续长度
rl最右端颜色连续长度
tag懒标记
pri优先级
*/
struct Node {
    int val,len,lv,rv,ll,rl,sz,ls,rs,tag,pri;
    Matrix mat,mat1;
} tr[N];
int cnt,rt;
void init (int val,int len) {
    ++cnt; 
    tr[cnt].val=val;
    tr[cnt].len=tr[cnt].sz=len;
    tr[cnt].mat=tr[cnt].mat1=get(val,len);
    tr[cnt].lv=tr[cnt].rv=val;
    tr[cnt].ll=tr[cnt].rl=len;
    tr[cnt].ls=tr[cnt].rs=0;
    tr[cnt].tag=0;
    tr[cnt].pri=rd();
}
void push_down(int u) {
    if (u && tr[u].tag) {
        int lc=tr[u].ls,rc=tr[u].rs;
        if (lc) {
            tr[lc].tag^=1; 
            tr[lc].val=-tr[lc].val;
            tr[lc].lv=-tr[lc].lv;
            tr[lc].rv=-tr[lc].rv;
            tr[lc].mat=calc(tr[lc].mat);
            tr[lc].mat1=calc(tr[lc].mat1);
        }
        if (rc) {
            tr[rc].tag^=1;
            tr[rc].val=-tr[rc].val;
            tr[rc].lv=-tr[rc].lv;
            tr[rc].rv=-tr[rc].rv;
            tr[rc].mat=calc(tr[rc].mat);
            tr[rc].mat1=calc(tr[rc].mat1);
        }
        tr[u].tag=0;
    }
}
void update (int u) {//push_up
    if (!u) return ;
    int lc=tr[u].ls,rc=tr[u].rs;
    tr[u].sz=tr[u].len; tr[u].mat1=tr[u].mat;
    tr[u].lv=tr[u].val; tr[u].ll=tr[u].len;
    tr[u].rv=tr[u].val; tr[u].rl=tr[u].len;
    if (lc) {
        tr[u].sz+=tr[lc].sz;
        tr[u].mat1=mul(tr[lc].mat1,tr[u].mat1);
        tr[u].lv=tr[lc].lv;
        tr[u].ll=tr[lc].ll;
    }
    if (rc) {
        tr[u].sz+=tr[rc].sz;
        tr[u].mat1=mul(tr[u].mat1,tr[rc].mat1);
        tr[u].rv=tr[rc].rv;
        tr[u].rl=tr[rc].rl;
    }
}
pair<int,int> split(int u,int k) {
    if (!u) return {0,0};
    push_down(u);
    int lsz=tr[tr[u].ls].sz;
    if (k<=lsz) {
        auto p=split(tr[u].ls,k);
        tr[u].ls=p.second;
        update(u);
        return {p.first,u};
    }else if (k>=lsz+tr[u].len){
        auto p=split(tr[u].rs,k-lsz-tr[u].len);
        tr[u].rs=p.first;
        update(u);
        return {u,p.second};
    }else {
        int llen=k-lsz,rlen=tr[u].len-llen;
        init(tr[u].val,llen);
        int l_node=cnt;
        init(tr[u].val,rlen);
        int r_node=cnt;
        tr[l_node].ls=tr[u].ls;
        tr[r_node].rs=tr[u].rs;
        update(l_node); update(r_node);
        return {l_node,r_node};
    }
}
int merge(int x,int y) {
    if (!x || !y) return x|y;
    push_down(x); push_down(y);
    if (tr[x].rv==tr[y].lv) {
        int k=tr[x].sz-tr[x].rl;
        auto p=split(x,k);
        int x_1=p.first,lst=p.second;
        auto q=split(y,tr[y].ll);
        int last=q.first,y_1=q.second;
        tr[lst].len+=tr[last].len;
        tr[lst].mat=tr[lst].mat1=get(tr[lst].val,tr[lst].len);
        tr[lst].rs=tr[last].rs;
        update(lst);
        return merge(merge(x_1,lst),y_1);
    }
    if (tr[x].pri<tr[y].pri) {
        tr[x].rs=merge(tr[x].rs,y);
        update(x); return x;
    }else {
        tr[y].ls=merge(x,tr[y].ls);
        update(y); return y;
    }
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    int n,m;
    cin>>n>>m;
    rt=0;
    if (n>1) {
        init(1,n-1);//建立根节点，因为初始d数组均为 1
        rt=cnt;
    }
    int lst=0;
    while (m--) {
        int op,l_,r_,l,r;
        cin>>op>>l_>>r_;
        if (op==0) {
            l=(l_+lst)%n+2;
            r=(r_+lst)%n+2;
            auto p1=split(rt,l-2);
            auto p2=split(p1.second,r-l+1);//取出区间[l-1,r-1]进行取反
            int u=p2.first,b=p2.second;
            if (u) {
                tr[u].tag^=1;
                tr[u].val=-tr[u].val;
                tr[u].lv=-tr[u].lv;
                tr[u].rv=-tr[u].rv;
                tr[u].mat=calc(tr[u].mat);
                tr[u].mat1=calc(tr[u].mat1);
            }
            rt=merge(p1.first,u);
            rt=merge(rt,b);//重新合并
        }else {
            l=(l_+lst)%n+1;
            r=(r_+lst)%n+1;
            int k; cin>>k;
            int res=0;
            if (!k) res=1;
            else if (k>=2) res=2;
            else if (k==1) {
                if (l==r) res=2;
                else {
                    auto p1=split(rt,l-1);
                    auto p2=split(p1.second,r-l);//取出区间[l,r-1]进行矩阵乘法得出答案
                    int u=p2.first;
                    Matrix m=u?tr[u].mat1:Matrix(1,0,0,1);
                    res=(m.a+m.b+m.c+m.d)%mod;
                    rt=merge(p1.first,merge(u,p2.second));//重新合并
                }
            }
            cout<<res<<"\n";
            lst=res;
        }
    }
    return 0;
}
```
