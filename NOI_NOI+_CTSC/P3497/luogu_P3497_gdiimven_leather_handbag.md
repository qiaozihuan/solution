::::info[题面]{open}
一个排列 $a_i$，问是否可以通过用两个栈，改成递增的顺序。
::::

感觉题解都写难了，不用主席树啊。

首先考虑单个栈。对于 $3$ 个数，当出现 $a_3<a_1<a_2$ 时，首先 $a_1$ 和 $a_2$ 入栈，$a_3$ 因为是最小的故入栈后弹出，发现之后应该先弹出 $a_1$ 但 $a_1$ 在下边无法弹出。即无法使用单栈维护。$a_2$ 必须要放在第二个栈里。

进行归纳：当初始排列出现两个数 $a_i$ 和 $a_j$，$i<j,a_i>a_j$。如果 $a_i$ 前面出现比 $a_j$ 小的数，那么这个数在 $a_i$ 入栈前就弹出了，不管。如果比 $a_i$ 大，则入栈后在 $a_i$ 弹出之后弹出没毛病。但如果在 $a_i$ 和 $a_j$ 之间，则 $a_i$ 必须放到另一个栈里，与 $a_j$ 和前面的数不同。

发现这样的关系可以构成一个二分图，考虑从后往前逆推，处理后缀最小值，把不能放在同一个栈里的数连边，判奇环即可。

发现时间复杂度爆了，对于每组数，要和所有对应值域内的点连边，时间复杂度 $O(n^2)$。

考虑线段树优化，维护区间最大值，最小值，后缀最小值。对于每个值，处理左右边染色，在值域范围内就继续往下搜。最后模拟一遍。

::::info[代码]

```cpp
int n,a[N],c[N],R[N],cnt=1;
struct node{int mx,mn,r;}t[N<<2];
stack<int> s1,s2;
queue<int> q;
void push_up(int p){
    t[p].mx=max(t[ls(p)].mx,t[rs(p)].mx);
    t[p].mn=min(t[ls(p)].mn,t[rs(p)].mn);
    t[p].r=min(t[ls(p)].r,t[rs(p)].r);
}
void build(int p,int l,int r){
    if(l==r){
        t[p].mn=t[p].mx=a[l];
        t[p].r=R[l];
        return;
    }
    int mid=(l+r)>>1;
    build(ls(p),l,mid);
    build(rs(p),mid+1,r);
    push_up(p);
}
void del(int p,int l,int r,int id){
    if(l==r){
        t[p].mn=t[p].r=INF;
        t[p].mx=0;
        return;
    }
    int mid=(l+r)>>1;
    if(id<=mid) del(ls(p),l,mid,id);
    else del(rs(p),mid+1,r,id);
    push_up(p);
}
void update(int p,int l,int r,int ql,int qr,int u,int f){
    if(ql>qr||l>qr||r<ql) return;
    if(f&&(t[p].mx<=R[u]||t[p].mn>=a[u])) return;
    if(!f&&(t[p].mx<=a[u]||t[p].r>=a[u])) return;
    if(l==r){
        c[l]=3-c[u];q.push(l);
        t[p].mn=t[p].r=INF;
        t[p].mx=0;
        return;
    }
    int mid=(l+r)>>1;
    update(ls(p),l,mid,ql,qr,u,f);
    update(rs(p),mid+1,r,ql,qr,u,f);
    push_up(p);
}
signed main(){
    read(n);R[n]=INF;
    rep(i,1,n) read(a[i]);
    dop(i,1,n-1) R[i]=min(R[i+1],a[i+1]);
    build(1,1,n);
    rep(i,1,n)
        if(!c[i]){
            c[i]=1;q.push(i);
            del(1,1,n,i);
            while(!q.empty()){
                int u=q.front();q.pop();
                update(1,1,n,1,u-1,u,1);
                update(1,1,n,u+1,n,u,0);
            }
        }
    rep(i,1,n){
        if(c[i]==1) s1.push(a[i]);
        else s2.push(a[i]);
        while(1){
            if(!s1.empty()&&s1.top()==cnt) s1.pop();
            else if(!s2.empty()&&s2.top()==cnt) s2.pop();
            else break;
            ++cnt;
        }
    }
    if(cnt==n+1){
        cout<<"TAK\n";
        rep(i,1,n) cout<<c[i]<<" ";
    }else cout<<"NIE";
    return 0;
}
```
::::
