### Solution

考虑建 Trie。对每个节点开一棵平衡树，包含其作为前缀的所有 $s_i$ 的信息，需要支持查询排名和单点修改。用平衡树的话就是将查询到的点所对应串的所有前缀在 Trie 上跳出来，依次删插更新一下。时间复杂度 $\mathcal{O}(|s| m \log n )$。

### Code

```cpp
/* ChongYun */
#include<bits/stdc++.h>
#define File(s,t) freopen(s".in","r",stdin),freopen(t".out","w",stdout)
#define Time() cerr<<fixed<<setprecision(6)<<1.*(double)(clock()-__st)/CLOCKS_PER_SEC<<"s\n"
#define Memory() cerr<<fixed<<setprecision(6)<<1.*fabs(&__t-&__s)/1024./1024.<<"MB\n"
char __s; clock_t __st;
#define ll long long
#define ldb long double
#define ull unsigned long long
#define reg register

#define break ({break;})
#define continue ({continue;})

using namespace std;

#define pii pair<int,int>
#define fir first
#define sec second

#define _LIMIT(x) (x>='a'&&x<='z')
#define flush() fwrite(obuf,1,O-obuf,stdout)
#define putchar(x) ((O==obuf+(1<<21))&&(flush(),O=obuf)),*O++=x
char buf[1<<23],*p1=buf,*p2=buf,obuf[1<<23],*O=obuf;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
inline char gc(){ reg char ch=getchar();while(!_LIMIT(ch))ch=getchar();return ch; }

inline int read(){
	reg int x=0,f=1;
	reg char ch=getchar();
	while(ch<'0'||ch>'9'){ if(ch=='-') f=-1;ch=getchar(); }
	while(ch>='0'&&ch<='9') x=x*10+(ch^48),ch=getchar();
	return x*f;
}
inline int read(string &s){
	s=""; reg char ch=getchar();
    while(!_LIMIT(ch)) ch=getchar();
    while(_LIMIT(ch)) s+=ch,ch=getchar();
	return (int)s.size();
}
inline void write(int x){
	if(x<0) x=-x,putchar('-');
	if(x>9) write(x/10);
	putchar((x%10)^48);
}
inline void write(int x,char ch){ write(x),putchar(ch); }
inline void write(string s){  for(reg int i=0;i<(int)s.size();++i) putchar(s[i]); }
struct Flush{ ~Flush(){ flush(); } }_;
const int N=5e5+5;
int n,q;
string s;
struct Node{
    int x; string s;
    bool operator < (const Node u)const{ return (x^u.x)?(x>u.x):(s<u.s); }
    bool operator <= (const Node u)const{ return (x^u.x)?(x>u.x):(s<=u.s); }
};
int root[N*10],tot,pl,pr,px;
struct FHQ{ int ls,rs,siz,rnd; Node val; }T[N*10]; 
#define ls(p) T[p].ls
#define rs(p) T[p].rs
#define val(p) T[p].val
#define siz(p) T[p].siz
#define rnd(p) T[p].rnd
int NewNode(Node x){ T[++tot]={0,0,1,rand(),x}; return tot; }
void P(int x=0){ pl=pr=0,px=x; }
void pushup(int p){ siz(p)=siz(ls(p))+siz(rs(p))+1; }
void split(int p,Node x,int &l,int &r){
    if(!p) return l=r=0,void();
    if(val(p)<x) split(rs(l=p),x,rs(p),r);
    else split(ls(r=p),x,l,ls(p));
    pushup(p);
}
void Split(int p,Node x,int &l,int &r){
    if(!p) return l=r=0,void();
    if(val(p)<=x) Split(rs(l=p),x,rs(p),r);
    else Split(ls(r=p),x,l,ls(p));
    pushup(p);
}
int Merge(int l,int r){
    if(!l||!r) return l+r;
    if(rnd(l)<=rnd(r)){
        rs(l)=Merge(rs(l),r);
        return pushup(l),l;
    }
    ls(r)=Merge(l,ls(r));
    return pushup(r),r;
}
void Ins(int &rt,Node x){
    P(NewNode(x)),split(rt,x,pl,pr);
    rt=Merge(pl,Merge(px,pr));
}
void Del(int &rt,Node x){
    P(),split(rt,x,pl,pr);
    Split(pr,x,px,pr);
    px=Merge(ls(px),rs(px));
    rt=Merge(pl,Merge(px,pr));
}
void upd(int &rt,Node u){ Del(rt,u),++u.x,Ins(rt,u); }
Node kth(int p,int x){
    if(siz(ls(p))+1==x) return val(p);
    if(siz(ls(p))+1>x) return kth(ls(p),x);
    return kth(rs(p),x-siz(ls(p))-1);
}
int to[N*10][26],cnt;
void Ins(string str,int len){
    Ins(root[0],{0,str});
    for(int i=0,p=0;i<len;++i){
        int ch=str[i]-'a';
        if(!to[p][ch]) to[p][ch]=++cnt;
        p=to[p][ch],Ins(root[p],{0,str});
    }
}
namespace Tracy{
    void Main(){
        srand(time(0)); n=read();
        for(int i=1,len;i<=n;++i) len=read(s),Ins(s,len);
        q=read();
        while(q--){
            int len=read(s),x=read(),p=0,flg=0;
            for(int i=0;i<len;++i){
                p=to[p][s[i]-'a'];
                if(!p) flg=1,break;
            } 
            if(flg) write("404Error\n");
            else{ 
                Node u=kth(root[p],min(siz(root[p]),x));
                p=0,write(u.s+'\n'); 
                upd(root[0],u);
                for(char ch:u.s) p=to[p][ch-'a'],upd(root[p],u);
            }
        }
    }
	char __t;
    int Reznik(int T=1){
        __st=clock();
	    while(T--) Main();
	    return /*Time(),Memory(),*/0;
    }
}

signed main(){ 
	// File("","");
	return Tracy::Reznik(); 
}

```
