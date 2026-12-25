额，自己发明了 cdq 套 cdq。但好像很正常。

------------

考虑优化一个显然 dp：$f_i$ 表示以 $i$ 结尾的最长单调不降子序列长度。你发现 $f_i\gets \max(f_j+1)$ 的 $j$ 必须满足 $i,j$ 在四维偏序上都 $i\geq j$。

考虑类似三维偏序，我们使用 cdq 分治套 cdq 分治。

对于第一维 $a$，排序解决。

第二维 $b$，cdq 分治，把区间掰成两半。像三维偏序的 dp 一样，先把左边区间的 $f$ 值全部处理出来，再左右各自排序，然后进行归并。

归并操作有些不同之处，需要重新考虑左边的数怎样对右边进行贡献。可以发现对于 $(c_i,d_i)$，它想对 $(c_j,d_j)$ 做 $dp_i+1$ 的贡献当且仅当 $c_i\geq c_j\land d_i\geq d_j$。那么转移过程相当于我们需要一个数据结构，每次在二维平面上插入一个带权点，或查询一个矩形内部点的最大权。

比较暴力的 ds 方案可以直接使用 KDT，但也可以考虑离线。

可以发现，加上时间维之后这个问题转化为了一个三维偏序。按照时间维排序，然后把操作按照 $c$ 从大到小排序之后掰成两半，考虑左边的插入操作对右边的询问做的贡献，那么只需要一个支持求区间最大值的线段树解决掉 $d$ 维就可以了。

回到外层 cdq 之后记得要继续递归考虑右区间 $f$。

talk is cheap，代码感觉清晰一些：

```cpp
int n;
struct node{
    int a,b,c,d;
    int dp;
} p[N];
struct query{
    int op,x,y,w;
    int t,id,ans;
} q[N<<1];
int tot;
void conb(int id,int op){
    tot++;
    q[tot]={op,p[id].c,p[id].d,p[id].dp,tot,id,0};   
}
bool cmpa(node x,node y){
    if(x.a==y.a){
        if(x.b==y.b){
            if(x.c==y.c) return x.d<y.d;
            return x.c<y.c;
        }
        return x.b<y.b;
    }
    return x.a<y.a;
}
bool cmpb(node x,node y){
    if(x.b==y.b){
        if(x.c==y.c) return x.d<y.d;
        return x.c<y.c;
    }
    return x.b<y.b;
}
bool cmpx(query &x,query &y){
    if(x.x==y.x){
        if(x.y==y.y) return x.id<y.id;
        return x.y<y.y;
    }
    return x.x<y.x;
}
bool cmpt(query &x,query &y){
    if(x.t==y.t){
        if(x.x==y.x){
            if(x.y==y.y) return x.id<y.id;
            return x.y<y.y;
        }
        return x.x<y.x;
    }
    return x.t<y.t;
}
#define mid (l+r>>1)
int rt;
struct Segment_Tree{
    int tot;
    int maxn[N*40],ls[N*40],rs[N*40];
    void insert(int &p,ll l,ll r,int d,int x){
        if(!p){
            tot++;
            p=tot;
        }
        if(l==r) return maxn[p]=max(maxn[p],x),void();
        if(d<=mid) insert(ls[p],l,mid,d,x);
        else insert(rs[p],mid+1,r,d,x);
        maxn[p]=max(maxn[ls[p]],maxn[rs[p]]);
    }
    int query(int p,ll l,ll r,int ml,int mr){
        if(!p) return 0;
        if(ml<=l&&r<=mr) return maxn[p];
        int ans=0;
        if(ml<=mid) ans=max(ans,query(ls[p],l,mid,ml,mr));
        if(mid<mr) ans=max(ans,query(rs[p],mid+1,r,ml,mr));
        return ans;
    }
} T;
void querycdq(int l,int r){
    if(l==r) return p[q[l].id].dp=max(p[q[l].id].dp,(q[l].ans+1)*(q[l].op==2)),void();
    querycdq(l,mid);
    sort(q+l,q+mid+1,cmpx);
    sort(q+mid+1,q+r+1,cmpx);
    int i=l,j=mid+1;
    // cout<<"!"<<l<<" "<<r<<endl;
    while(j<=r){
        while(i<=mid&&q[i].x<=q[j].x){
            if(q[i].op==1) T.insert(rt,0,V+V,q[i].y+V,q[i].w);
            // cout<<q[i].x<<" "<<q[i].y<<" "<<q[i].w<<"!"<<endl;
            i++;
        }
        q[j].ans=max(q[j].ans,T.query(rt,0,V+V,1,q[j].y+V));
        // cout<<q[j].op<<"?"<<q[j].id<<"///"<<q[j].y<<" "<<q[j].ans<<endl;
        j++;
    }
    rt=0;
    fr1(i,1,T.tot) T.ls[i]=T.rs[i]=T.maxn[i]=0;
    T.tot=0;
    sort(q+mid+1,q+r+1,cmpt);
    querycdq(mid+1,r);
}
void cdq(int l,int r){
    if(l==r) return;
    cdq(l,mid);
    sort(p+l,p+mid+1,cmpb);
    sort(p+mid+1,p+r+1,cmpb);
    int i=l,j=mid+1;
    tot=0;
    while(j<=r){
        while(i<=mid&&p[i].b<=p[j].b) conb(i,1),i++;
        conb(j,2);
        j++;
    }
    // cout<<l<<","<<r<<","<<tot<<"!"<<endl;
    querycdq(1,tot);
    sort(p+mid+1,p+r+1,cmpa);
    cdq(mid+1,r);
}
#undef mid
int main(){
#ifdef Griffin
    freopen("hack.txt","r",stdin);
    freopen("out.txt","w",stdout);
#endif
    ios::sync_with_stdio(false);
    cin>>n;
    fr1(i,1,n) p[i].dp=1;
    fr1(i,1,n) cin>>p[i].a>>p[i].b>>p[i].c>>p[i].d;
    sort(p+1,p+n+1,cmpa);
    cdq(1,n);
    int ans=0;
    fr1(i,1,n) ans=max(ans,p[i].dp);
    cout<<ans<<'\n';
    ET;
}
//ETERNAL LOVE FOR Zhang Junhao, Mu Zhicheng and Zuo Hang.
//ALL FOR Zhang Junhao.
```
