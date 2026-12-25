第一问直接模拟。

第二问我们处理出来能被删掉的颜色，再用能被删掉的颜色拓展下去，队列维护。

我们用 set 维护每一行和每一列。

认为 $r,c,n$ 同阶，时间复杂度 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
// #pragma GCC optimize(1)
// #pragma GCC optimize(2)
// #pragma GCC optimize(3,"Ofast")
#define int long long
#define y0 Y0
#define y1 Y1
#define debug(...) fprintf(stderr,__VA_ARGS__)
#define min(a,b) (a<b?a:b) 
#define max(a,b) (a>b?a:b)
#define P pair<int,int>
#define x first
#define y second
#define modd(x) (((x)%mod+mod)%mod) 
#define rd read()
#define lowbit(x) ((x)&(-x))
#define abs(x) ((x)<0?-(x):(x))
#define submod(x,y,mod) (((x-=y)<0)&&(x+=mod))
#define addmod(x,y,mod) (((x+=y)>=mod)&&(x-=mod))
mt19937 rnd(time(0));
// char buf[1<<23],*p1=buf,*p2=buf,obuf[1<<23],*O=obuf;
// #define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
inline int read(int u=0, char c=getchar(), bool f=false){
    for(;!isdigit(c);c=getchar()) f|=c=='-';
    for(;isdigit(c);c=getchar()) u=(u<<1)+(u<<3)+(c^'0');
    return f?-u:u;
}
inline void wt(int x){
    if(x<0) x=-x,putchar('-');
    if(x>9) wt(x/10);
    putchar((x%10)^'0');
}
inline void wt(int x,char k){wt(x),putchar(k);}
// const int inf=~0U>>1,linf=~0ULL>>1;
const int mod=998244353,g=3,gi=332748118;
const int N=1e5+10;
int r,c,n,a_[N],b_[N],c_[N],d_[N],ans1;
bool vis[N];
set<P>xs[N],ys[N];
set<P>::iterator it;
string s="LRUD";
vector<pair<pair<int,int>,pair<char,char> > >ans;
void del(P pos,int col){
    xs[pos.x].erase({pos.y,col}),ys[pos.y].erase({pos.x,col});
}
void insert(P pos,int col){
    xs[pos.x].insert({pos.y,col}),ys[pos.y].insert({pos.x,col});
}
void clear(){
    for(int i=1;i<=r;i++) xs[i].clear();
    for(int i=1;i<=c;i++) ys[i].clear();
}
void input(){
    r=rd,c=rd,n=rd;
    for(int i=1;i<=n;i++) a_[i]=rd,b_[i]=rd,c_[i]=rd,d_[i]=rd;
}
void reset(){
    clear();
    for(int i=1;i<=n;i++){
        insert({a_[i],b_[i]},i);
        insert({c_[i],d_[i]},i);
    }
}
bool check_1(int x,int y){
    it=xs[x].lower_bound({y,0});
    if(it==xs[x].end()) return 0;
    return (*it).x==y;
}
P getpos(int x,int y,char op){
    if(check_1(x,y)) return {0,0};
    if(op=='R'){
        it=xs[x].lower_bound({y,0});
        if(it==xs[x].end()) return {0,0};
        return {x,(*it).x};
    }
    if(op=='L'){
        it=xs[x].lower_bound({y,0});
        if(it==xs[x].begin()) return {0,0};
        return {x,(*--it).x};
    }
    if(op=='D'){
        it=ys[y].lower_bound({x,0});
        if(it==ys[y].end()) return {0,0};
        return {(*it).x,y};
    }
    if(op=='U'){
        it=ys[y].lower_bound({x,0});
        if(it==ys[y].begin()) return {0,0};
        return {(*--it).x,y};
    }
    return {0,0};
}
void move(int x,int y,char op1,char op2){
    P lpos=getpos(x,y,op1);
    if(!lpos.x) return ;
    int col1=(*it).y;
    P rpos=getpos(x,y,op2);
    if(!rpos.x) return ;
    int col2=(*it).y;
    if(col1!=col2) return ;
    ans1++;
    del(lpos,col1),del(rpos,col1);
}
void solve1(){
    int m=rd;
    while(m--){
        int x,y;
        char op1,op2;
        cin>>x>>y>>op1>>op2;
        move(x,y,op1,op2);
    }
    wt(ans1,'\n');
}
bool check(int col){
    int x1=a_[col],y1=b_[col],x2=c_[col],y2=d_[col];
    if(x1==x2){
        if(y1>y2) swap(y1,y2);
        if(y1+1==y2) return 0;
        P pos=getpos(x1,y1+1,'R');
        if(pos.x&&(*it).y==col){
            del({x1,y1},col),del({x2,y2},col);
            ans.push_back({{x1,y1+1},{'L','R'}});
            return 1;
        }
        return 0;
    }
    if(y1==y2){
        if(x1>x2) swap(x1,x2);
        if(x1+1==x2) return 0;
        P pos=getpos(x1+1,y1,'D');
        if(pos.x&&(*it).y==col){
            del({x1,y1},col),del({x2,y2},col);
            ans.push_back({{x1+1,y1},{'U','D'}});
            return 1;
        }
        return 0;
    }
    char opt[10];
    int cnt=0;
    if(!check_1(x2,y1)){
        for(char op:s){
            P pos=getpos(x2,y1,op);
            if(pos.x&&(*it).y==col) opt[++cnt]=op;
        }
        if(cnt==2){
            del({x1,y1},col),del({x2,y2},col);
            ans.push_back({{x2,y1},{opt[1],opt[2]}});
            return 1;             
        }  
    }cnt=0;
    if(!check_1(x1,y2)){
        for(char op:s){
            P pos=getpos(x1,y2,op);
            if(pos.x&&(*it).y==col) opt[++cnt]=op;
        }
        if(cnt==2){
            del({x1,y1},col),del({x2,y2},col);
            ans.push_back({{x1,y2},{opt[1],opt[2]}});
            return 1;             
        }  
    }
    return 0;
}
void solve2(){
    queue<int>q;
    for(int i=1;i<=n;i++) if(check(i)) q.push(i),vis[i]=1;
    while(!q.empty()){
        int u=q.front();
        q.pop();
        int col[10],cnt=0,x1=a_[u],y1=b_[u],x2=c_[u],y2=d_[u];
        for(char op:s){
            P pos=getpos(x1,y1,op);
            if(pos.x) col[++cnt]=(*it).y;
            pos=getpos(x2,y2,op);
            if(pos.x) col[++cnt]=(*it).y;
        }
        for(int i=1;i<=cnt;i++) if(!vis[col[i]]&&check(col[i])) q.push(col[i]),vis[col[i]]=1;
    }
    wt(ans.size(),'\n');
    for(auto i:ans) wt(i.x.x,' '),wt(i.x.y,' '),putchar(i.y.x),putchar(' '),putchar(i.y.y),putchar('\n');
}
main(){
//freopen("eliminate.in","r",stdin);
//freopen("eliminate.out","w",stdout);
    input();
    reset();
    solve1();
    reset();
    solve2();
    return 0;
}
```
