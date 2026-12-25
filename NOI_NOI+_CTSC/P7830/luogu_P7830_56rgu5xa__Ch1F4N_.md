这个结构自由度太高了，定位什么的很难，考虑找方法把结构的一些子结构确定下来。

注意到关键结论：当你经过了一个点 $u$ 并离开了其子树后，后面再次进入点 $u$ 时一定会按照一个固定的顺序遍历其所有儿子再回去。

你发现我们对于每个点似乎只在乎其是否被经过了，令 $S$ 为所有被经过至少一次的点构成的集合，注意到当集合 $S$ 不变时，树上的移动路径一定是按照固定顺序遍历一个点的所有儿子序列或者儿子序列前缀。

也就是说，如果你在第一次经过点 $u$ 后，还没到根时，将 $u$ 的儿子序列的一个后缀禁用掉，那么集合 $S$ 固定时移动路径就是欧拉序（跳过被禁用的子树）。

显然 $S$ 只会变化 $O(n)$ 次，维护集合 $S$ 的变化可以考虑先认为 $S$ 固定按照上面的规则走，一旦走到一个不在 $S$ 中的点 $x$ 时就将 $x$ 加入 $S$。

至此我们知道了 $S$ 变化的所有时刻，接下来回答询问就很简单了，对于每个询问定位出其对应的集合 $S$，然后按照上面的规则直接跳到答案即可。

维护集合 $S$ 的变化与回答询问可以使用线段树维护欧拉序，定位询问的集合 $S$ 可以使用优先队列。

时间复杂度 $O((n+q) (\log n + \log q))$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int maxn = 1.6e6+114;
vector<int> E[maxn>>1];
int L[maxn>>1],R[maxn>>1];
int dfncnt;
int node[maxn];
int ban[maxn>>1];
void dfs(int u,int fa){
    vector<int> e;
    int back=-1;
    if(u!=1){
        int j=0;
        for(int i=0;i<E[u].size();i++){
            if(E[u][i]==fa){
                j=i;
                break;
            }
        }
        if(j!=E[u].size()-1){
            back=E[u].back();
        }else ban[u]=-1e18;
        for(int i=j+1;i<E[u].size();i++) e.push_back(E[u][i]);
        for(int i=0;i<j;i++) e.push_back(E[u][i]); 
    }else e=E[u],ban[u]=-1e18;
    ++dfncnt;
    L[u]=dfncnt;
    node[dfncnt]=u;
    for(int v:e){
        dfs(v,u);
        ++dfncnt;
        node[dfncnt]=u;
        if(v==back) ban[u]=dfncnt; 
    }
    R[u]=dfncnt;
}
int ans[maxn>>1];
priority_queue< pair<int,int> > id;//(-k,id)
struct ds{
    int tr[maxn<<2];//没有推平标记
    int Sum[maxn<<2];
    int sum[maxn<<2];//有推平标记
    int tag[maxn<<2];//区间推平为 0
    void pushup(int cur){
        tr[cur]=tr[cur<<1]+tr[cur<<1|1];
        sum[cur]=(sum[cur<<1]+sum[cur<<1|1])*(tag[cur]^1);
        Sum[cur]=Sum[cur<<1]+Sum[cur<<1|1];
    }
    void upd(int cur,int lt,int rt,int pos,int c){
        if(lt==rt){
            tr[cur]=sum[cur]=c;
            Sum[cur]=c^1;
            return ;
        }
        int mid=(lt+rt)>>1;
        if(pos<=mid) upd(cur<<1,lt,mid,pos,c);
        else upd(cur<<1|1,mid+1,rt,pos,c);
        pushup(cur);
    }
    void cover(int cur,int lt,int rt,int l,int r){
        if(rt<l||r<lt) return ;
        if(l<=lt&&rt<=r){
            tag[cur]=1;
            sum[cur]=0;
            Sum[cur]=0;
            return ;
        }
        int mid=(lt+rt)>>1;
        cover(cur<<1,lt,mid,l,r);
        cover(cur<<1|1,mid+1,rt,l,r);
        pushup(cur);
    }
    void delet(int cur,int lt,int rt,int l,int r){
        if(rt<l||r<lt) return ;
        if(l<=lt&&rt<=r){
            tag[cur]=0;
            sum[cur]=tr[cur];
            Sum[cur]=(rt-lt+1)-tr[cur];
            return ;
        }
        int mid=(lt+rt)>>1;
        delet(cur<<1,lt,mid,l,r);
        delet(cur<<1|1,mid+1,rt,l,r);
        pushup(cur);
    }
    int Ask(int cur,int lt,int rt,int l,int &k){
        if(rt<l) return -1;
        if(tag[cur]==1) return -1;
        if(l<=lt){
            if(Sum[cur]>=k){
                if(lt==rt){
                    if(k>1){
                        return -1;
                    }
                    k=0;
                    return lt;
                }
                int mid=(lt+rt)>>1;
                if(Sum[cur<<1]>=k) return Ask(cur<<1,lt,mid,l,k);
                else{
                    k-=Sum[cur<<1];
                    return Ask(cur<<1|1,mid+1,rt,l,k);
                }
            }else{
                k-=Sum[cur];
                return -1;
            }
        }
        int mid=(lt+rt)>>1;
        if(mid<l){
            return Ask(cur<<1|1,mid+1,rt,l,k);
        }else{
            int res=Ask(cur<<1,lt,mid,l,k);
            if(res!=-1) return res;
            return Ask(cur<<1|1,mid+1,rt,l,k);
        }
    }
    int ask(int cur,int lt,int rt,int l,int &k){
        if(rt<l) return -1;
        if(tag[cur]==1) return -1;
        if(l<=lt){
            if(sum[cur]>=k){
                if(lt==rt){
                    if(k>1){
                        return -1;
                    }
                    k=0;
                    return lt;
                }
                int mid=(lt+rt)>>1;
                if(sum[cur<<1]>=k) return ask(cur<<1,lt,mid,l,k);
                else{
                    k-=sum[cur<<1];
                    return ask(cur<<1|1,mid+1,rt,l,k);
                }
            }else{
                k-=sum[cur];
                return -1;
            }
        }
        int mid=(lt+rt)>>1;
        if(mid<l){
            return ask(cur<<1|1,mid+1,rt,l,k);
        }else{
            int res=ask(cur<<1,lt,mid,l,k);
            if(res!=-1) return res;
            return ask(cur<<1|1,mid+1,rt,l,k);
        }
    }
    int query(int cur,int lt,int rt,int l,int r){
        if(rt<l||r<lt||tag[cur]==1) return 0;
        if(l<=lt&&rt<=r) return sum[cur];
        int mid=(lt+rt)>>1;
        return query(cur<<1,lt,mid,l,r)+query(cur<<1|1,mid+1,rt,l,r);
    }
}chifan[1];
//chifan[0] 最开始是空的，用来激活并找到答案
//chifan[1] 最开始是满的，用来找到需要激活的位置
vector<int> pos[maxn>>1];
vector< pair<int,int> > seq;
int cst;
int n,q;
namespace IO{
    const int SIZE=1<<21;
    static char ibuf[SIZE],obuf[SIZE],*iS,*iT,*oS=obuf,*oT=oS+SIZE-1;
    int qr;
    char qu[55],c;
    bool f;
    #define getchar() (IO::iS==IO::iT?(IO::iT=(IO::iS=IO::ibuf)+fread(IO::ibuf,1,IO::SIZE,stdin),(IO::iS==IO::iT?EOF:*IO::iS++)):*IO::iS++)
    #define putchar(x) *IO::oS++=x,IO::oS==IO::oT?flush():0
    #define flush() fwrite(IO::obuf,1,IO::oS-IO::obuf,stdout),IO::oS=IO::obuf
    #define puts(x) IO::Puts(x)
    template<typename T>
    inline void read(T&x){
        for(f=1,c=getchar();c<48||c>57;c=getchar())f^=c=='-';
        for(x=0;c<=57&&c>=48;c=getchar()) x=(x<<1)+(x<<3)+(c&15); 
        x=f?x:-x;
    }
    template<typename T>
    inline void write(T x){
        if(!x) putchar(48); if(x<0) putchar('-'),x=-x;
        while(x) qu[++qr]=x%10^48,x/=10;
        while(qr) putchar(qu[qr--]);
    }
    inline void Puts(const char*s){
        for(int i=0;s[i];++i)
            putchar(s[i]);
        putchar('\n');
    }
    struct Flusher_{~Flusher_(){flush();}}io_flusher_;
}
using IO::read;
using IO::write;
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    read(n),read(q);
    for(int i=1;i<=n;i++){
        int k;
        read(k);
        vector<int> son(k);
        for(int j=0;j<k;j++){
            read(son[j]);
        }
        for(int j=1;j<k;j++) E[i].push_back(son[j]);
        E[i].push_back(son[0]);
    }
    for(int i=1;i<=q;i++){
        int k;
        read(k);
        k++;
        id.push({-k,i});
    }
    dfs(1,0);
    dfncnt--;//最后一个根视为下一次的开始
    for(int i=1;i<=dfncnt;i++) pos[node[i]].push_back(i);
    for(int i=1;i<=dfncnt;i++) chifan[0].upd(1,1,dfncnt,i,0);
    while(chifan[0].tr[1]<dfncnt){
        int tail=0;
        while(1){
            int k=1;
            int x=chifan[0].Ask(1,1,dfncnt,1,k);
            if(x==-1) break;
            //激活位置 x
            int step=chifan[0].query(1,1,dfncnt,tail+1,x)+1;
            if(tail!=0){
                while(id.size()>0&&-id.top().first<cst+step){
                    int k=-id.top().first,ID=id.top().second;
                    id.pop();
                    int st=k-cst+1;
                    ans[ID]=node[chifan[0].ask(1,1,dfncnt,tail,st)];
                }  
            }else{
                while(id.size()>0&&-id.top().first<cst+step){
                    int k=-id.top().first,ID=id.top().second;
                    id.pop();
                    int st=k-cst;
                    ans[ID]=node[chifan[0].ask(1,1,dfncnt,1,st)];
                } 
            }            
            tail=x;
            cst+=step;
            int col=node[x];
            for(int y:pos[col]){
                chifan[0].upd(1,1,dfncnt,y,1);
            }
            //第一次被激活禁用一些区间
            if(L[col]+1<=ban[col]){
                chifan[0].cover(1,1,dfncnt,L[col]+1,ban[col]);
                seq.push_back({L[col]+1,ban[col]});
            }
        }
        //tail 到 末尾
        if(tail!=0){
            if(tail<=dfncnt){
                int step=chifan[0].query(1,1,dfncnt,tail+1,dfncnt);
                while(id.size()>0&&-id.top().first<=cst+step){
                    int k=-id.top().first,ID=id.top().second;
                    id.pop();
                    int st=k-cst+1;
                    ans[ID]=node[chifan[0].ask(1,1,dfncnt,tail,st)];
                }
                cst+=step;
            }            
        }else assert(0);
        //解除禁用的区间
        for(pair<int,int> now:seq){
            chifan[0].delet(1,1,dfncnt,now.first,now.second);
        }
        seq.clear();
    }
    while(id.size()>0){
        int k=-id.top().first,ID=id.top().second;
        id.pop();
        k-=cst;
        k--;
        k%=dfncnt;
        k++;
        ans[ID]=node[k];
    }
    for(int i=1;i<=q;i++) write(ans[i]),putchar('\n');
    return 0;
}
```
