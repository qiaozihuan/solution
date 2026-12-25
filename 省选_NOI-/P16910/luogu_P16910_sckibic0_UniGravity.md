闲话：高二老登退役三个月后发现洛谷居然和 Milthm 联动，所以来玩了。

首先看到这类数据小、限制多的题目可以优先往 dp 方向思考。

主要难点在于如何刻画 B 栈，如果将栈全记下来显然不可能。一个比较经典的想法是提前计算贡献，即在入栈时就先考虑好其会不会出栈并先加到总和上。

记变量 $l$ 表示栈当前的大小，再记 $b$ 表示**钦定栈底的 $b$ 个数会留在栈中不被弹出**，而其它数**必定被弹出**。

入栈时，若 $l\neq b$ 则说明栈顶的数必须要被弹出，则接下来塞入的数也会在某时刻被弹出，$l\gets l+1$，并往总和里提前加上这个数。如果 $l=b$，则可以选择不弹出该数，$l\gets l+1,b\gets b+1$，或弹出该数。

弹栈时，若 $l>b$ 则直接弹栈。否则要判断 $b$ 是否为零，因为**当 B 空时也可以执行操作**，否则为不合法操作，不转移。

那么可以设计 dp：$f_{i,p,l,b}$ 表示进行到第 $i$ 次操作，当前到了 A 队列中第 $p$ 个数，B 栈大小为 $l$，底部 $b$ 个不弹出。而 $f$ 中记录一个 pair，表示从起始状态有多少种方法到达这个状态，以及其对应的所有方案和。

转移 $O(1)$，总时间复杂度 $O(n^4)$。

发现我们只关系 $l,b$ 的相对大小和 $b$ 是否为零。因此只需要将 $b$ 的值域控制在 $\{0,1\}$ 内即可。优化掉一维后，时间复杂度 $O(n^3)$。

```cpp
// World.recall(you);
#include<bits/stdc++.h>
#define ll long long
#define pii pair<int,int>
#define forto(i,a,b) for(int i=(a),_##i(b);i<=_##i;i++)
#define forbk(i,a,b) for(int i=(a),_##i(b);i>=_##i;i--)
#define forv(i,a) for(int i(0),_##i(a);i<_##i;i++)
#define il inline
#define eb emplace_back
#define mkp make_pair
using namespace std;
il int read(){
    int x=0,f=1;char c=getchar();
    while(c<'0'||'9'<c)c=='-'?(f=-1):0,c=getchar();
    while('0'<=c&&c<='9')x=x*10+c-'0',c=getchar();
    return x*f;
}

const int N=405,P=998244353;

pii f[N][N/2][N/2][2];
struct D{
    int id,pos,len,btm;
    il pii* getv(){
        return &(f[id][pos][len][btm]);
    }
};
vector<D>q[N];
int n,m,a[N],op[N];
il void addto(int &x,int y){
    x+=y;if(x>=P)x-=P;
}

il void upd(int id,int pos,int len,int btm,int add1,int add2){
    D t={id,pos,len,btm};
    pii* p=t.getv();
    if(!(p->first))q[id].eb(t);
    addto(p->first,add1),addto(p->second,add2);
}

il void work(){
    // f.clear();
    memset(f,0,sizeof(f));
    n=read(),m=read();
    forto(i,1,n)a[i]=read();
    forto(i,1,m)op[i]=read();
    forto(i,0,m+1)q[i].clear();
    D bg=(D){1,1,0,0},t;
    pii* p;
    q[1].eb(bg),bg.getv()->first=1;
    forto(i,1,m){
        for(D d:q[i]){
            pii cur={d.getv()->first,d.getv()->second};
            if(op[i]==1||op[i]==3||op[i]==5||op[i]==7){
                if(d.pos<=n){
                    upd(i+1,d.pos+1,d.len,d.btm,cur.first,(cur.second+1ll*cur.first*a[d.pos])%P);
                }else{
                    upd(i+1,d.pos,d.len,d.btm,cur.first,cur.second);
                }
            }
            if(op[i]==2||op[i]==3||op[i]==6||op[i]==7){
                if(d.pos<=n){
                    if(d.btm==d.len){
                        int tmp=max(d.btm,1);
                        upd(i+1,d.pos+1,tmp,tmp,cur.first,cur.second);
                    }
                    upd(i+1,d.pos+1,d.len+1,d.btm,cur.first,(cur.second+1ll*cur.first*a[d.pos])%P);
                }else{
                    upd(i+1,d.pos,d.len,d.btm,cur.first,cur.second);
                }
            }
            if(op[i]==4||op[i]==5||op[i]==6||op[i]==7){
                if(d.len>d.btm){
                    upd(i+1,d.pos,d.len-1,d.btm,cur.first,cur.second);
                }else if(d.len==0){
                    upd(i+1,d.pos,d.len,d.btm,cur.first,cur.second);
                }
            }
        }
        q[i].clear();
    }
    int ans=0;
    for(D d:q[m+1]){
        if(d.btm!=d.len)continue;
        addto(ans,d.getv()->second);
    }
    q[m+1].clear();
    printf("%d\n",ans);
}
signed main(){int t=read(),c=read();while(t--)work();return 0;}
```
