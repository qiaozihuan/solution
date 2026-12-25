区间复制模板。

本题难点在于操作 1/2，即区间复制操作。对于区间复制 $k$ 次，我们可以利用倍增维护，需要 $O(\log k)$ 次区间复制。

显然不能把整棵子树都复制一遍，所以考虑重复使用一些子树，修改时再将子树分离，这个思路就等价于可持久化平衡树。时间复杂度取决于平衡树的选择。

1. FHQ-Treap：每次合并 $x,y$ 的时间复杂度为 $O(\log(sz_x+sz_y))$。由于倍增时合并的两棵树的大小是 $O(n)$，所以每次合并的时间复杂度就是 $O(\log n)$，合并 $\log k$ 次的时间复杂度就是 $O(\log k\log n)$。空间复杂度是 $O(n+m\log k\log n)$，这个做法显然卡不过去。
2. WBLT：令 $sz_x\ge sz_y$，则每次合并 $x,y$ 的时间复杂度为 $O\left(\log\left(\dfrac{sz_x}{sz_y}\right)\right)$。由于倍增时合并的两棵树的大小是相同的，所以每次合并的时间复杂度就是 $O(1)$，合并 $O(\log k)$ 次就是 $O(\log k)$。空间复杂度是 $O(n+m(\log k+\log n))$。

:::success[FHQ-Treap]
```cpp
#include<bits/stdc++.h>
#define For(i,j,k) for(int i=(j);i<=(k);i++)
#define dFor(i,j,k) for(int i=(j);i>=(k);i--)
using namespace std;
#define MAXN 100005
#define MAXM 35
random_device rd;
mt19937 Rand(rd());
int n,m;
char a[MAXN];
struct Node{
    int ls,rs,val,pri;
    int sz,sum;
    bool rev;
}tr[MAXN*512];
int cnt=0;
int New(int x){
    int c=++cnt;
    tr[c].val=tr[c].sum=x;
    tr[c].sz=1;
    tr[c].pri=Rand();
    return c;
}
inline int clone(int c){
    tr[++cnt]=tr[c];
    return cnt;
}
inline void Update(int c){
    tr[c].sz=tr[tr[c].ls].sz+tr[tr[c].rs].sz+1;
    tr[c].sum=tr[tr[c].ls].sum+tr[tr[c].rs].sum+tr[c].val;
}
inline int Rev(int c){
    if(!c) return 0;
    c=clone(c);
    swap(tr[c].ls,tr[c].rs);
    tr[c].rev^=1;
    return c;
}
inline void Down(int c){
    if(tr[c].rev){
        tr[c].ls=Rev(tr[c].ls);
        tr[c].rs=Rev(tr[c].rs);
        tr[c].rev=0;
    }
}
int Merge(int x,int y){
    if(!x) return y;
    if(!y) return x;
    if(tr[x].pri<tr[y].pri){
        Down(x);
        x=clone(x);
        tr[x].rs=Merge(tr[x].rs,y);
        Update(x);
        return x;
    }else{
        Down(y);
        y=clone(y);
        tr[y].ls=Merge(x,tr[y].ls);
        Update(y);
        return y;
    }
}
void Split(int c,int k,int &x,int &y){
    if(!c){
        x=y=0;
        return ;
    }
    Down(c);
    if(k>=tr[tr[c].ls].sz+1){
        x=clone(c);
        Split(tr[x].rs,k-tr[tr[x].ls].sz-1,tr[x].rs,y);
        Update(x);
    }else{
        y=clone(c);
        Split(tr[y].ls,k,x,tr[y].ls);
        Update(y);
    }
}
int rt;
int Build(int l,int r){
    if(l==r) return New(a[l]-'0');
    int mid=(l+r)>>1;
    return Merge(Build(l,mid),Build(mid+1,r));
}
int query(int c,int k){
    if(tr[c].val&&tr[tr[c].ls].sum+tr[c].val==k){
        return tr[tr[c].ls].sz+1;
    }
    Down(c);
    if(tr[tr[c].ls].sum>=k) return query(tr[c].ls,k);
    else return tr[tr[c].ls].sz+1+query(tr[c].rs,k-tr[tr[c].ls].sum-tr[c].val);
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin>>n;
    For(i,1,n){
        cin>>a[i];
    }
    rt=Build(1,n);
    cin>>m;
    while(m--){
        int op;
        cin>>op;
        if(op==1){
            int l,r,k;
            cin>>l>>r>>k;
            int x,y,z;
            Split(rt,l-1,x,y);
            Split(y,r-l+1,y,z);
            static int p[MAXM];
            p[0]=y;
            int i=0;
            while((1<<(i+1))<=k){
                i++;
                p[i]=Merge(p[i-1],p[i-1]);
            }
            int u=0;
            For(j,0,i){
                if((k>>j)&1){
                    u=Merge(u,p[j]);
                }
            }
            rt=Merge(Merge(x,u),z);
        }else if(op==2){
            int l,r,k;
            cin>>l>>r>>k;
            int x,y,z;
            Split(rt,l-1,x,y);
            Split(y,r-l+1,y,z);
            static int p[MAXM],q[MAXM];
            p[0]=y;q[0]=Rev(y);
            int i=0;
            while((1<<(i+1))<=k){
                i++;
                p[i]=Merge(p[i-1],q[i-1]);
                q[i]=Merge(q[i-1],p[i-1]);
            }
            int u=0;
            bool b=0;
            dFor(j,i,0){
                if((k>>j)&1){
                    int now=b?q[j]:p[j];
                    u=Merge(u,now);
                    b^=1;
                }
            }
            rt=Merge(Merge(x,u),z);
        }else if(op==3){
            int l,r;
            cin>>l>>r;
            int x,y,z;
            Split(rt,l-1,x,y);
            Split(y,r-l+1,y,z);
            rt=Merge(x,z);
        }else{
            int k;
            cin>>k;
            if(tr[rt].sum<k) cout<<-1<<'\n';
            else cout<<query(rt,k)<<'\n';
        }
    }
    return 0;
}
```
:::
https://www.luogu.com.cn/record/270082668
:::success[WBLT]
```cpp
#include<bits/stdc++.h>
#define For(i,j,k) for(int i=(j);i<=(k);i++)
#define dFor(i,j,k) for(int i=(j);i>=(k);i--)
using namespace std;
#define MAXN 100005
#define MAXM 35
int n,m;
char a[MAXN];
int rt;
struct Node{
    int ls,rs,sz,sum;
    bool rev;
}tr[MAXN*128];
int tot=0;
inline int New(int x){
    int c=++tot;
    tr[c].ls=tr[c].rs=0;
    tr[c].sz=1;
    tr[c].sum=x;
    tr[c].rev=0;
    return c;
}
inline int clone(int c){
    int u=++tot;
    tr[u]=tr[c];
    return u;
}
inline void Update(int c){
    tr[c].sz=tr[tr[c].ls].sz+tr[tr[c].rs].sz;
    tr[c].sum=tr[tr[c].ls].sum+tr[tr[c].rs].sum;
}
inline int Rev(int c){
    if(!c) return 0;
    c=clone(c);
    swap(tr[c].ls,tr[c].rs);
    tr[c].rev^=1;
    return c;
}
inline void Down(int c){
    if(!tr[c].rev) return ;
    tr[c].ls=Rev(tr[c].ls);
    tr[c].rs=Rev(tr[c].rs);
    tr[c].rev=0;
}
inline int Join(int x,int y){
    int c=++tot;
    tr[c].ls=x;
    tr[c].rs=y;
    Update(c);
    return c;
}
int Build(int l,int r){
    if(l==r) return New(a[l]-'0');
    int mid=(l+r)>>1;
    return Join(Build(l,mid),Build(mid+1,r));
}
const double alpha=1-sqrt(2)/2,delta=alpha/(1-alpha);
int Merge(int x,int y){
    if(!x) return y;
    if(!y) return x;
    if(tr[x].sz>=delta*tr[y].sz&&tr[y].sz>=delta*tr[x].sz){
        return Join(x,y);
    }
    if(tr[x].sz<=tr[y].sz){
        Down(y);
        int ls=tr[y].ls,rs=tr[y].rs;
        if(tr[rs].sz>=alpha*(tr[x].sz+tr[y].sz)){
            return Merge(Merge(x,ls),rs);
        }
        Down(ls);
        return Merge(Merge(x,tr[ls].ls),Merge(tr[ls].rs,rs));
    }else{
        Down(x);
        int ls=tr[x].ls,rs=tr[x].rs;
        if(tr[ls].sz>=alpha*(tr[x].sz+tr[y].sz)){
            return Merge(ls,Merge(rs,y));
        }
        Down(rs);
        return Merge(Merge(ls,tr[rs].ls),Merge(tr[rs].rs,y));
    }
}
void Split(int c,int k,int &x,int &y){
    if(!c||!k){
        x=0;y=c;
        return ;
    }
    if(k==tr[c].sz){
        x=c;y=0;
        return ;
    }
    Down(c);
    if(k<=tr[tr[c].ls].sz){
        Split(tr[c].ls,k,x,y);
        y=Merge(y,tr[c].rs);
    }else{
        Split(tr[c].rs,k-tr[tr[c].ls].sz,x,y);
        x=Merge(tr[c].ls,x);
    }
}
int query(int c,int k){
    if(!tr[c].ls) return 1;
    Down(c);
    if(tr[tr[c].ls].sum>=k) return query(tr[c].ls,k);
    else return tr[tr[c].ls].sz+query(tr[c].rs,k-tr[tr[c].ls].sum);
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin>>n;
    For(i,1,n){
        cin>>a[i];
    }
    rt=Build(1,n);
    cin>>m;
    while(m--){
        int op;
        cin>>op;
        if(op==1){
            int l,r,k;
            cin>>l>>r>>k;
            int x,y,z;
            Split(rt,l-1,x,y);
            Split(y,r-l+1,y,z);
            static int p[MAXM];
            p[0]=y;
            int i=0;
            while((1<<(i+1))<=k){
                i++;
                p[i]=Join(p[i-1],p[i-1]);
            }
            int u=0;
            For(j,0,i){
                if((k>>j)&1){
                    u=Merge(u,p[j]);
                }
            }
            rt=Merge(Merge(x,u),z);
        }else if(op==2){
            int l,r,k;
            cin>>l>>r>>k;
            int x,y,z;
            Split(rt,l-1,x,y);
            Split(y,r-l+1,y,z);
            static int p[MAXM],q[MAXM];
            p[0]=y;q[0]=Rev(y);
            int i=0;
            while((1<<(i+1))<=k){
                i++;
                p[i]=Join(p[i-1],q[i-1]);
                q[i]=Join(q[i-1],p[i-1]);
            }
            int u=0;
            bool b=0;
            dFor(j,i,0){
                if((k>>j)&1){
                    int now=b?q[j]:p[j];
                    u=Merge(u,now);
                    b^=1;
                }
            }
            rt=Merge(Merge(x,u),z);
        }else if(op==3){
            int l,r;
            cin>>l>>r;
            int x,y,z;
            Split(rt,l-1,x,y);
            Split(y,r-l+1,y,z);
            rt=Merge(x,z);
        }else{
            int k;
            cin>>k;
            if(tr[rt].sum<k) cout<<-1<<'\n';
            else cout<<query(rt,k)<<'\n';
        }
    }
    return 0;
}
```
:::
https://www.luogu.com.cn/record/270082975

另一道板子：https://www.luogu.com.cn/problem/P5350
