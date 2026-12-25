绷不住了，[P13084](https://www.luogu.com.cn/article/yupko21x)，后面忘了。

Upd：应当补充对解法进一步的说明，解法应在代码外使用正常文字书写，而不应只体现在代码中。

---

有最大权值限制，一眼 Kruskal 重构树。

对于每个节点其在重构树上的根链中深度最小的仍然满足权值限制的点，其子树内的点即为可达连通块内的点。

于是之后的问题变成带修子树内颜色种类数。

肯定需要先树剖一遍压扁成区间问题。

然后就变成带修区间颜色种数。

鉴定为【模板】带修莫队，后面忘了。

普通莫队的基础上加一维时间维就好了。

时间复杂度 $O(N^{\frac53})$。

哦多一个操作是求瓶颈最短路，Kruskal 重构树上找 LCA 就好了。前面处理过倍增数组，图省事可以直接用倍增求。

然后莫队的时候开桶以权值为下标，注意到宝石颜色范围是 $\text{intmax}$，需要离散化。不过这里相对大小不重要直接按读入顺序重编号会更好写一点。

~~[咦怎么被卡常了？](https://www.luogu.com.cn/discuss/1272923)~~

```cpp
#include<bits/stdc++.h>
#define N 200005
struct IO {
    static const int inSZ = 1 << 17;
    char inBuf[inSZ], *in1, *in2;
    template<class T> inline __attribute((always_inline))
    T read() {
        if (in1 > inBuf + inSZ - 32) [[unlikely]] {
            auto len = in2 - in1;
            memcpy(inBuf, in1, len);
            in1 = inBuf, in2 = inBuf + len;
            in2 += fread(in2, 1, inSZ - len, stdin);
            if (in2 != inBuf + inSZ) *in2 = 0;
        }
        T res = 0;
        unsigned char c;
        bool neg = 0;
        while ((c = *in1++) < 48) neg = c == 45;
        while (res = res * 10 + (c - 48), (c = *in1++) >= 48);
        return neg ? -res : res;
    }
    static const int outSZ = 1 << 21;
    char outBuf[outSZ], *out;
    template<class T> inline __attribute((always_inline))
    void write(T x) {
        if (out > outBuf + outSZ - 32) [[unlikely]]
        {
            fwrite(outBuf, 1, out - outBuf, stdout), out = outBuf;
		}
        if (!x) return *out++ = 48, void();
        if (x < 0) *out++ = 45, x = -x;
        alignas(2) const char* digits =
        "0001020304050607080910111213141516171819"
        "2021222324252627282930313233343536373839"
        "4041424344454647484950515253545556575859"
        "6061626364656667686970717273747576777879"
        "8081828384858687888990919293949596979899";
        alignas(64) static char buf[20];
        char* p = buf + 20;
        while (x >= 10) memcpy(p -= 2, digits + x % 100 * 2, 2), x /= 100;
        if (x) *--p = 48 + x;
        auto len = buf + 20 - p;
        memcpy(out, p, len), out += len;
    }
    void init() {
        in1 = in2 = inBuf + inSZ;
        out = outBuf;
    }
    ~IO() { fwrite(outBuf, 1, out - outBuf, stdout); }
} IO;
template<class T = int> inline T read() {
    return IO.read<T>();
}
template<class T> inline void print(T x, char c) {
    IO.write(x), *IO.out++ = c;
}
template<class T> inline void print(T x) {
    IO.write(x);
}
inline __attribute((always_inline)) void printCh(char c) {
    *IO.out++ = c;
}
using namespace std;
int kuai;
int a[N],b[N<<1];
int n,m,Q;
struct fish{
    int u,v,w;
};
inline bool cmp(fish x,fish y){
    return x.w<y.w;
}
vector<fish>ev;
int fa[N<<1];
inline int find(int x){
    return x==fa[x]?x:fa[x]=find(fa[x]);
}
vector<int>ve[N<<1];
int f[N<<1];
int l[N<<1];
int r[N<<1];
int dfn[N<<1],dfnn;
int ta[N<<1],ta2[N<<1];
int fath[N<<1][25];
int dep[N<<1];
void dfs(int x){
    dfn[x]=++dfnn;
    ta2[dfnn]=ta[dfnn]=b[x];
    l[x]=dfnn;
    for(int i:ve[x])dep[i]=dep[x]+1,dfs(i),fath[i][0]=x;
    r[x]=dfnn;
}
int ans[N<<1];
struct que{
    int l,r,t,id;
};
struct update{
    int id,x,y;
};
bool pmc(que x,que y){
    if(x.l/kuai!=y.l/kuai)return x.l<y.l;
    if(x.r/kuai!=y.r/kuai)return x.r<y.r;
    return x.t<y.t;
}
int t[N<<1];
int flc;
inline void ins(int x){
    if(x<=0)return;
    if(t[x]==0)flc++;
    t[x]++;
}
inline void del(int x){
    if(x<=0)return;
    t[x]--;
    if(t[x]==0)flc--;
}
int L=1,R=0,T=0;
inline void Upd(update x){
    if(x.id>=L&&x.id<=R){
        del(x.x);
        ins(x.y);
    }
    ta[x.id]=x.y;
}
signed main(){
    IO.init();
    n=read(),m=read(),Q=read();
    unordered_map<int,int>mp;int nid=0;
    for(int i=1;i<=n;i++){
        b[i]=read();
        if(mp[b[i]]==0)
        mp[b[i]]=++nid;
        b[i]=mp[b[i]];
    }
    for(int i=1;i<=m;i++){
        int u=read(),v=read(),w=read();
        ev.push_back({u,v,w});
    }
    sort(ev.begin(),ev.end(),cmp);
    for(int i=1;i<=n+n;i++)fa[i]=i;
    for(int i=n+1;i<=n+n;i++)b[i]=-1;
    for(fish i:ev){
        if(find(i.u)==find(i.v))continue;
        i.u=find(i.u);
        i.v=find(i.v);
        n++;
        ve[n].push_back(i.u);
        ve[n].push_back(i.v);
        fa[i.u]=n;
        fa[i.v]=n;
        f[n]=i.w;
    }
    dep[n]=1;
    dfs(n);
    for(int i=1;i<=20;i++)
    for(int j=1;j<=n;j++)
    fath[j][i]=fath[fath[j][i-1]][i-1];
    vector<update>upd;
    vector<update>und;
    vector<que>q;
    upd.push_back({-1,-1,-1});
    und.push_back({-1,-1,-1});
    for(int i=1;i<=Q;i++){
        ans[i]=-1;
        int op=read();
        if(op==1){
            int id=read();
            int p=read();
            if(mp[p]==0)mp[p]=++nid;
            p=mp[p];
            upd.push_back({dfn[id],ta2[dfn[id]],p});
            und.push_back({dfn[id],p,ta2[dfn[id]]});
            ta2[dfn[id]]=p;
        }else if(op==3){
            int id=read(),x=read();
            for(int j=20;j>=0;j--)
            if(fath[id][j]&&f[fath[id][j]]<=x)
            id=fath[id][j];
            if(f[id]<=x)q.push_back({l[id],r[id],upd.size()-1,i});
            else ans[i]=0;
        }else{
            int x=read(),y=read();
            if(dep[x]<dep[y])swap(x,y);
            for(int j=20;j>=0;j--)
            if(dep[fath[x][j]]>=dep[y])x=fath[x][j];
            if(x==y){
                ans[i]=f[x];
                continue;
            }
            for(int j=20;j>=0;j--)
            if(fath[x][j]!=fath[y][j])
            x=fath[x][j],y=fath[y][j];
            if(x!=y)x=fath[x][0],y=fath[y][0];
            ans[i]=f[x];
        }
    }
    kuai=max((int)pow(n,2.0/3),10);
    sort(q.begin(),q.end(),pmc);
    for(que i:q){
        while(L>i.l)L--,ins(ta[L]);
        while(R<i.r)R++,ins(ta[R]);
        while(T<i.t)T++,Upd(upd[T]);
        while(L<i.l)del(ta[L]),L++;
        while(R>i.r)del(ta[R]),R--;
        while(T>i.t)Upd(und[T]),T--;
        ans[i.id]=flc;
    }
    for(int i=1;i<=Q;i++)
    if(ans[i]!=-1)print(ans[i],'\n');
    return 0;
}
//「嗯，煮好了。盘子你自己准备。」

// 如此宣布的「女儿」解开围裙。
// 她将整只锅子端到桌上。

//「我等好久了。哎呀，我从到这里来之前就饿坏了。」
//「挑这种时间回来，我也只能帮你把剩菜加热而已。」

//「女儿」一脸若无其事地说道，不过她大概只是为了掩饰难为情。
// 这间养育院并没有富裕到能剩下满满一锅炖菜。

// 不过，青年装作没发觉这点。

//「谢啦。」
// 他只说了这么一句。

//「又没什么好谢的。」
//「女儿」坐到餐桌对面，然后卖弄似的用手托腮。
```
