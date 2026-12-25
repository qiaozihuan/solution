考虑设 $d_i=i$ 表示第 $i$ 个块的位置，每次操作使 $[k+1,n]$ 区间减一，然后线段树二分维护即可。

对于维护块的维护，考虑启发式合并，将小的块暴力加到大的上。具体的，对于每个块，分别维护块的高度，答案，长度，递增和递减的单调队列，单调队列维护高度和淘汰数，然后分类讨论。

- $sz_k>sz_{k+1}$，对于递减的单调队列，直接将小块的每个数压进去即可，对于递增的单调队列，累加淘汰数量，并找到比大块对尾大的单调队列小块的位置即可。

- $sz_k\le sz_{k+1}$，反过来，同理。

对于具体的贡献，压队列时，遇到比自己矮的，贡献加 $topz\times(h_i-h_j)$，其中 $h_i-h_j$ 表示高度差，$topz$ 表示 $j$ 淘汰了多少。遇到一个最大的就反悔减回去即可。

```cpp
int n,h[N],k,id[N];
struct tree{int l,r,add,mx;}t[N<<2];
void push_up(int p){t[p].mx=max(t[ls(p)].mx,t[rs(p)].mx);}
void push_down(int p){
    if(t[p].add){
        t[ls(p)].add+=t[p].add;
        t[rs(p)].add+=t[p].add;
        t[ls(p)].mx+=t[p].add;
        t[rs(p)].mx+=t[p].add;
        t[p].add=0;
    }
}
void build(int p,int l,int r){
    t[p].l=l,t[p].r=r;
    if(l==r){
        t[p].mx=id[l];
        return;
    }
    int mid=(l+r)>>1;
    build(ls(p),l,mid);
    build(rs(p),mid+1,r);
    push_up(p);
}
void update(int p,int l,int r){
    if(t[p].l>=l&&t[p].r<=r){
        t[p].add--;t[p].mx--;
        return;
    }
    int mid=(t[p].l+t[p].r)>>1;
    push_down(p);
    if(l<=mid) update(ls(p),l,r);
    if(r>mid) update(rs(p),l,r);
    push_up(p);
}
int query(int p,int d){
    if(t[p].l==t[p].r) return t[p].l;
    push_down(p);
    if(d<=t[ls(p)].mx) return query(ls(p),d);
    else return query(rs(p),d);
}
struct node{
    int sz,v;
    deque<PI> l,r;
    deque<int> g;
};
node a[N];
signed main(){
    read(n);
    rep(i,1,n){
        read(h[i]);
        a[i].sz=1;
        a[i].g.pb(h[i]);
        a[i].l.pb({h[i],1});
        a[i].r.pb({h[i],1});
        id[i]=i;
    }
    build(1,1,n);
    rep(i,1,n-1){
        read(k);
        int it=query(1,k),it2=query(1,k+1);
        if(a[it].sz>=a[it2].sz){
            a[it].sz+=a[it2].sz;
            update(1,it2,n);
            for(auto j:a[it2].g){
                int cnt=1;
                while(j>a[it].r.back().fi){
                    PI u=a[it].r.back();
                    a[it].r.pop_back();
                    cnt+=u.se;
                    a[it].v+=(j-u.fi)*u.se;
                    if(a[it].r.empty()){
                        a[it].v-=(cnt-1)*(j-u.fi);
                        break;
                    }
                }
                a[it].r.pb({j,cnt});
            }
            for(auto j:a[it2].g) a[it].g.pb(j);
            for(auto j:a[it2].l){
                if(j.fi>a[it].l.back().fi) a[it].l.pb(j);
                else a[it].l.back().se+=j.se;
            }
            a[it2].l.clear();
            a[it2].r.clear();
            a[it2].g.clear();
            a[it2].sz=a[it2].v=0;
            put(a[it].v);
        }else{
            a[it2].sz+=a[it].sz;
            update(1,it,n);
            for(int jj=a[it].g.size()-1;jj>=0;jj--){
                auto j=a[it].g[jj];
                int cnt=1;
                while(j>a[it2].l.front().fi){
                    PI u=a[it2].l.front();
                    a[it2].l.pop_front();
                    cnt+=u.se;
                    a[it2].v+=(j-u.fi)*u.se;
                    if(a[it2].l.empty()){
                        a[it2].v-=(cnt-1)*(j-u.fi);
                        break;
                    }
                }
                a[it2].l.push_front({j,cnt});
            }
            for(int jj=a[it].g.size()-1;jj>=0;jj--){
                auto j=a[it].g[jj]; 
                a[it2].g.push_front(j);
            }
            for(int jj=a[it].r.size()-1;jj>=0;jj--){
                auto j=a[it].r[jj]; 
                if(j.fi>=a[it2].r.front().fi) a[it2].r.push_front(j);
                else a[it2].r.front().se+=j.se;
            }
            a[it].l.clear();
            a[it].r.clear();
            a[it].g.clear();
            a[it].sz=a[it].v=0;
            put(a[it2].v);
        }
    }
    return 0;
}
```
