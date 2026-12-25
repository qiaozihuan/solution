颜色段均摊。

对每个颜色段维护一棵动态开点线段树，线段树节点维护值域在 $[l,r]$ 的数的数量，第一次出现的数的数量。用一棵树状数组来维护前缀的答案，即可快速查询。

根据颜色段均摊，最多发生 $O(n+m)$ 次线段树分裂。因为一次线段树分裂最多产生 $O(\log n)$ 个节点，所以总共只会存在 $O((n+m)\log n)$ 个节点。而每次线段树合并的代价是 $O(\text{删除节点数})$，所以总时间复杂度均摊 $O((n+m)\log n)$。

:::success[Code]
```cpp
#include<bits/stdc++.h>
#define For(i,j,k) for(int i=(j);i<=(k);i++)
#define dFor(i,j,k) for(int i=(j);i>=(k);i--)
using namespace std;
struct IO {
#define MAXSIZE (1 << 21)
#define isdigit(x) (x >= '0' && x <= '9')
  char buf[MAXSIZE], *p1, *p2;
  char pbuf[MAXSIZE], *pp;
  IO() : p1(buf), p2(buf), pp(pbuf) {}

  ~IO() { fwrite(pbuf, 1, pp - pbuf, stdout); }
  char gc() {
    if (p1 == p2) p2 = (p1 = buf) + fread(buf, 1, MAXSIZE, stdin);
    return p1 == p2 ? ' ' : *p1++;
  }

  void read(int &x) {
    bool neg = false;
    x = 0;
    char ch = gc();
    for (; !isdigit(ch); ch = gc())
      if (ch == '-') neg = true;
    if (neg)
      for (; isdigit(ch); ch = gc()) x = x * 10 + ('0' - ch);
    else
      for (; isdigit(ch); ch = gc()) x = x * 10 + (ch - '0');
  }
  void read(long long &x) {
    bool neg = false;
    x = 0;
    char ch = gc();
    for (; !isdigit(ch); ch = gc())
      if (ch == '-') neg = true;
    if (neg)
      for (; isdigit(ch); ch = gc()) x = x * 10 + ('0' - ch);
    else
      for (; isdigit(ch); ch = gc()) x = x * 10 + (ch - '0');
  }

  void read(char *s) {
    char ch = gc();
    for (; isspace(ch); ch = gc());
    for (; !isspace(ch); ch = gc()) *s++ = ch;
    *s = 0;
  }

  void read(char &c) { for (c = gc(); isspace(c); c = gc()); }

  void push(const char &c) {
    if (pp - pbuf == MAXSIZE) fwrite(pbuf, 1, MAXSIZE, stdout), pp = pbuf;
    *pp++ = c;
  }

  void write(int x) {
    bool neg = false;
    if (x < 0) {
      neg = true;
      push('-');
    }
    static int sta[40];
    int top = 0;
    do {
      sta[top++] = x % 10;
      x /= 10;
    } while (x);
    if (neg)
      while (top) push('0' - sta[--top]);
    else
      while (top) push('0' + sta[--top]);
  }

  void write(int x, char lastChar) { write(x), push(lastChar); }
} io;
#define MAXN 1000005
int n,m,a[MAXN];
namespace SGT{
    bool vis[MAXN];
    struct Tree{
        int ls,rs,cnt,ans;
    }tr[MAXN*32];
    int cnt=0,st[MAXN*32],top=0;
    inline int New(){
        if(top) return st[top--];
        else return ++cnt;
    }
    inline void Del(int x){
        st[++top]=x;
        tr[x].ls=tr[x].rs=tr[x].cnt=tr[x].ans=0;
    }
    inline void update(int c){
        tr[c].cnt=tr[tr[c].ls].cnt+tr[tr[c].rs].cnt;
        tr[c].ans=tr[tr[c].ls].ans+tr[tr[c].rs].ans;
    }
    void modify(int &c,int L,int R,int x){
        if(!c) c=New();
        if(L==R){
            tr[c].cnt++;
            tr[c].ans=!vis[x];
            vis[x]=1;
            return ;
        }
        int mid=(L+R)>>1;
        if(x<=mid) modify(tr[c].ls,L,mid,x);
        else modify(tr[c].rs,mid+1,R,x);
        update(c);
    }
    int merge(int x,int y,int L,int R){
        if(!x) return y;
        if(!y) return x;
        if(L==R){
            tr[x].cnt+=tr[y].cnt;
            tr[x].ans|=tr[y].ans;
            Del(y);
            return x;
        }
        int mid=(L+R)>>1;
        tr[x].ls=merge(tr[x].ls,tr[y].ls,L,mid);
        tr[x].rs=merge(tr[x].rs,tr[y].rs,mid+1,R);
        update(x);
        Del(y);
        return x;
    }
    void split(int &u,int &v,int L,int R,int k,bool op){
        if(!u) return ;
        v=New();
        if(L==R){
            if(k>=tr[u].cnt){
                v=u;u=0;
            }else{
                tr[u].cnt-=k;
                tr[v].cnt+=k;
                if(op){
                    tr[v].ans=tr[u].ans;
                    tr[u].ans=0;
                }
            }
            return ;
        }
        int mid=(L+R)>>1;
        int cnt=tr[tr[u].ls].cnt;
        if(k>cnt){
            tr[v].ls=tr[u].ls;
            tr[u].ls=0;
            split(tr[u].rs,tr[v].rs,mid+1,R,k-cnt,op);
        }else{
            split(tr[u].ls,tr[v].ls,L,mid,k,op);
        }
        update(u);
        update(v);
    }
    int queryL(int c,int L,int R,int k){
        if(L==R) return tr[c].ans;
        int mid=(L+R)>>1;
        int cnt=tr[tr[c].ls].cnt;
        if(k>cnt){
            return tr[tr[c].ls].ans+queryL(tr[c].rs,mid+1,R,k-cnt);
        }else{
            return queryL(tr[c].ls,L,mid,k);
        }
    }
    int queryR(int c,int L,int R,int k){
        if(L==R) return tr[c].ans;
        int mid=(L+R)>>1;
        int cnt=tr[tr[c].rs].cnt;
        if(k>cnt){
            return tr[tr[c].rs].ans+queryR(tr[c].ls,L,mid,k-cnt);
        }else{
            return queryR(tr[c].rs,mid+1,R,k);
        }
    }
    inline int query(int c,int k,int op){
        if(k==0) return 0;
        if(op==0) return queryL(c,1,n,k);
        else return queryR(c,1,n,k);
    }
}
class Bit{
    private:
        int tr[MAXN];
    public:
        inline void add(int x,int k){
            while(x<=n){
                tr[x]+=k;
                x+=x&-x;
            }
        }
        inline int query(int x){
            int ans=0;
            while(x){
                ans+=tr[x];
                x-=x&-x;
            }
            return ans;
        }
};
class ODT{
    private:
        struct Node{
            int l,r,rt,f;
            inline bool operator <(const Node &t)const{
                return l<t.l;
            }
            Node(int l,int r,int rt,bool f):l(l),r(r),rt(rt),f(f){}
        };
        set<Node> s;
        Bit bit;
        auto split(int k){
            auto it=s.lower_bound(Node(k,0,0,0));
            if(it!=s.end()&&it->l==k) return it;
            it--;
            int l=it->l,r=it->r,rt=it->rt;
            bool f=it->f;
            int lst=SGT::tr[rt].ans;
            s.erase(it);
            if(f==0){
                int x=0;
                SGT::split(rt,x,1,n,k-l,1);
                s.insert(Node(l,k-1,x,f));
                bit.add(k-1,SGT::tr[x].ans);
                bit.add(r,SGT::tr[rt].ans-lst);
                return s.insert(Node(k,r,rt,f)).first;
            }else{
                int x=0;
                SGT::split(rt,x,1,n,r-k+1,0);
                s.insert(Node(l,k-1,rt,f));
                bit.add(k-1,SGT::tr[rt].ans);
                bit.add(r,SGT::tr[x].ans-lst);
                return s.insert(Node(k,r,x,f)).first;
            }
        }
        void assgin(int l,int r,bool t){
            auto itr=split(r+1),itl=split(l);
            int res=0;
            for(auto it=itl;it!=itr;it++){
                int rt=it->rt;
                bit.add(it->r,-SGT::tr[rt].ans);
                res=SGT::merge(res,rt,1,n);
            }
            s.erase(itl,itr);
            s.insert(Node(l,r,res,t));
            bit.add(r,SGT::tr[res].ans);
        }
    public:
        void init(){
            For(i,1,n){
                int rt=0;
                SGT::modify(rt,1,n,a[i]);
                bit.add(i,SGT::tr[rt].ans);
                s.insert(Node(i,i,rt,0));
            }
        }
        void modify(int l,int r){
            if(l<=r){
                assgin(l,r,0);
            }else{
                swap(l,r);
                assgin(l,r,1);
            }    
        }
        int query(int x){
            int ans=bit.query(x);
            auto it=s.upper_bound(Node(x,0,0,0));
            it--;
            if(it->r==x) return ans;
            else return ans+SGT::query(it->rt,x-it->l+1,it->f);
        }
}odt;
int main(){
    io.read(n);io.read(m);
    For(i,1,n){
        io.read(a[i]);
    }
    odt.init();
    int lst=0;
    while(m--){
        int l,r,x;
        io.read(l);io.read(r);io.read(x);
        l^=lst;r^=lst;x^=lst;
        odt.modify(l,r);
        lst=odt.query(x);
        io.write(lst,'\n');
    }
    return 0;
}
```

:::
