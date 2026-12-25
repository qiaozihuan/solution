不难发现是套路题。

首先序列上分块，块内维护每个每个党派的城市数量。

操作 $1$ 散块原地暴力重构，整块当未来日记做：不存在 $x$ 直接跳过，存在 $x$ 不存在 $y$ 直接将两者交换，都存在的话依然是重构整块。每当我们 $O(\sqrt n)$ 地重构时块内颜色数减少 $1$ 且一次操作最多让总共的块内颜色数增加 $2$，故总复杂度为 $O((n+q) \sqrt n)$。当然，针对交换的情况为了重构方便我们还是要知道每个颜色变成了什么，不妨直接用并查集维护，直接整一个 $O(1)$ 修改 $O(h)$ 爬一次的暴力并查集即可。当然爬完记得路径压缩保证每条边真的只被爬一次，由于一次修改最多在 $O(\sqrt n)$ 个块内新增 $O(\sqrt n)$ 条边又因为每条边只会被爬一次所以这里还是 $O(q \sqrt n)$ 的。不过为了应对把 $x$ 变成 $y$ 后又把 $z$ 变成 $x$ 的情况，我们需要维护一开始颜色编号，现在的颜色编号，每个编号对应的颜色。 

操作 $2$ 整块给块内党派打标记并根据其拥有的城市数量维护整块的军队数。

操作 $3$ 整块已经处理出来了，散块暴力数完事。

时间 $O((n+q) \sqrt n)$ 空间因为答案具有可加性所以逐块处理可以做 $O(n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 3e5;
const int B = 500;
long long a[maxn],n,q,C;
int c[maxn];
stack<int> cl;
long long tag[maxn];
int cnt[maxn],fa[maxn],f[maxn],now[maxn],last[maxn];//编号对应的真实颜色 当前某个颜色对应的编号 最初某个颜色对应的编号
int tot;
long long sum;
int found(int u){
	return fa[u]=(fa[u]==u?u:found(fa[u]));
}
void Clear(){
    while(cl.size()>0){
        now[cl.top()]=last[cl.top()]=tag[cl.top()]=cnt[cl.top()]=0;
        cl.pop();
    }
    for(int i=0;i<=tot;i++) fa[i]=f[i]=0;
    tot=sum=0;
}
void remove(int pos){
	int lt=(pos-1)*B+1;
    int rt=pos*B;
    for(int i=lt;i<=rt;i++) c[i]=f[found(last[c[i]])];
    for(int i=lt;i<=rt;i++) a[i]+=tag[c[i]];
    return ;
}
void build(int pos){
    Clear();
    int lt=(pos-1)*B+1;
    int rt=pos*B;
    for(int i=lt;i<=rt;i++) if(now[c[i]]==0) now[c[i]]=last[c[i]]=++tot,f[tot]=c[i],cl.push(c[i]);
	for(int i=lt;i<=rt;i++) fa[now[c[i]]]=now[c[i]],cnt[c[i]]++,sum+=a[i];
    return ;
}
void change(int pos,int x,int y){
	if(cnt[x]==0) return ;
    if(cnt[y]==0){
		swap(cnt[x],cnt[y]);
        swap(tag[x],tag[y]);
        now[y]=++tot;
        f[tot]=y;
        fa[now[x]]=fa[now[y]]=now[y];
        now[x]=0;
        cl.push(y);
        return ;
    }
    remove(pos);
    int lt=(pos-1)*B+1;
    int rt=pos*B;
    for(int i=lt;i<=rt;i++) if(c[i]==x) c[i]=y;
    build(pos);
    return ;
}
struct Query{
    int opt,l,r,x,y,v;
}Q[maxn];
long long answer[maxn];
void work(int pos){
    int Lt=B*(pos-1)+1,Rt=B*pos;
    build(pos);
    for(int i=1;i<=q;i++){
        if(Q[i].r<Lt||Q[i].l>Rt) continue;
        else if(Q[i].l<=Lt&&Rt<=Q[i].r){
            if(Q[i].opt==1){
                change(pos,Q[i].x,Q[i].y);
            }
            else if(Q[i].opt==2){
                if(cnt[Q[i].x]!=0){
                    tag[Q[i].x]+=Q[i].v;
                    sum+=1ll*cnt[Q[i].x]*Q[i].v;
                    cl.push(Q[i].x);
                }
            }else{
                answer[i]+=sum;
            }
        }else{
            remove(pos);//直到下次 build 前整块的预处理失效
            for(int j=max(Lt,Q[i].l);j<=min(Rt,Q[i].r);j++){
                if(Q[i].opt==1){
                    if(c[j]==Q[i].x) c[j]=Q[i].y;
                }else if(Q[i].opt==2){
                    if(c[j]==Q[i].x) a[j]+=Q[i].v;
                }else{
                    answer[i]+=a[j];
                }
            }
            build(pos);
        }
    }
    remove(pos);
}
int main(){
	//freopen("1.in","r",stdin);
	//freopen("1.out","w",stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
	cin>>n>>q>>C;
    for(int i=1;i<=n;i++) cin>>a[i];
    for(int i=1;i<=n;i++) cin>>c[i];
    for(int i=1;i<=q;i++){
        cin>>Q[i].opt>>Q[i].l>>Q[i].r;
        if(Q[i].opt==1) cin>>Q[i].x>>Q[i].y;
        else if(Q[i].opt==2) cin>>Q[i].x>>Q[i].v;
    }
    for(int i=1;i<=n/B+1;i++) work(i);
    for(int i=1;i<=q;i++) if(Q[i].opt==3) cout<<answer[i]<<"\n";
    return 0;
}
/*
3 5 3
1 2 3
1 2 3
1 1 3 3 2
1 1 3 1 3
1 1 3 2 1
2 1 3 1 4
3 2 3
*/
```
