宣扬一波 PAM 邪教。经过不懈努力终于把空间 [卡进去了](https://www.luogu.com.cn/record/221821227)，可喜可贺。~~唯一的缺点是场上没有调出来。~~

一个比较重要的性质就是如果你知道一个串长什么样子，或者说你知道了它的问号的分布情况，那么在知道它最后一位的位置 $i$ 的情况下你可以直接计算出这一个子串的贡献。

建出 PAM，转移字符时只需要考虑新增的这一个字符对答案额外的贡献，也就是其 fail 指针的答案加上该回文串的答案。注意若该回文串不满足问号个数超过区间一半的性质仍然需要统计其 fail 指针的答案，只是不需要额外把当前串答案考虑在内而已。

考虑把一个子串的贡献记为 $kx+b$ 的形式。$k$ 表示总共存在多少个问号，$b$ 为需要减掉的常数，$x$ 为子串末尾编号。转移是简单的。额外记录 $cn_p$ 表示 $p$ 代表的回文串共有多少个问号。转移时先统计 fail 指针的答案再统计当前串答案。这里如果不理解怎么处理贡献可以参考下面的代码。

接下来就是 PAM 的板子没有什么好说的，每跳到一个位置这个回文串对应的 $k,b$ 都算出来了直接加就完事。

这一切写完之后你会惊奇地发现得到了 [80pts](https://www.luogu.com.cn/record/221820657)，原因是 PAM 的空间复杂度过大。

观察一下发现最慢的点也只跑了不到 200ms。由于 PAM 的转移数和节点数均为线性，启发我们以时间换空间做到空间的线性，做法很简单，用链式前向星存储 PAM 的每条边，转移时遍历该节点的每一条边找到对应字符的转移即可。一条边最多有字符集个转移，保证了时间复杂度的正确。

时间复杂度 $O(nV)$。$V$ 是字符集。空间复杂度 $O(n)$。

```cpp
#include <bits/stdc++.h>
#define lint __int128
// #define int long long
#define fi first
#define se second
#define Il inline
#define vec vector
#define pb push_back
#define IT ::iterator
#define p_q priority_queue

using namespace std;
typedef long long ll;
typedef pair<int,int> pii;
typedef double db;
const int N=5e6,Inf=1e9;
const db eps=1e-9,pi=acos(-1.0);

mt19937 rnd(time(0));
Il int rint(int l,int r){return rnd()%(r-l+1)+l;}

Il void write(lint x){
    if(x<0){putchar('-');x=-x;}
    if(x>9)write(x/10);
    putchar(x%10+'0');
    return;
}

int n,id=1,lk[N+5],le[N+5],cn[N+5];
int Id=0,hd[N+5],nx[N+5],vl[N+5],ed[N+5];//链式前向星
lint ans=0;
pair<lint,lint>va[N+5],Va[N+5];
//va 表示一个串造成的总贡献，Va 表示单论这一个串不考虑其 fail 指针造成的总贡献
string s;

Il int fai(int md,int p){while(p-le[md]-1<1||s[p-le[md]-1]!=s[p])md=lk[md];return md;}

Il void add(int x,int y,int c){Id++;ed[Id]=y,vl[Id]=c,nx[Id]=hd[x],hd[x]=Id;return;}//PAM 加边

Il int jmp(int p,int c){for(int i=hd[p];i;i=nx[i])if(vl[i]==c)return ed[i];return 0;}//找到 PAM 上对应的转移

signed main(){
    cin>>n>>s;s=" "+s;lk[0]=lk[1]=1,le[1]=-1;
    for(int i=1,p=0;i<=n;i++){
        int c=(s[i]=='?'?0:s[i]-'a'+1);p=fai(p,i);
        int t=jmp(p,c);
        if(!t){
            id++,lk[id]=jmp(fai(lk[p],i),c),le[id]=le[p]+2,add(p,id,c);
            cn[id]=cn[p]+(c?0:(p^1?2:1)),Va[id]={Va[p].fi,Va[p].se-cn[p]};//减去 cn[p] 的原因是所有问号都往前移了一位
            if(!c){
                if(p^1)Va[id].fi+=2ll,Va[id].se-=le[p]+1;//这里减去的是位置 i 对应过去的问号的编号
                else Va[id]={1,0};//此时为单个问号字符特殊处理
            }
            va[id]=va[lk[id]];//继承 fail 指针答案
            if((cn[id]<<1)>=le[id])va[id].fi+=Va[id].fi,va[id].se+=Va[id].se;//如果当前串合法才统计其贡献
        }
        p=jmp(p,c);ans+=va[p].fi*i+va[p].se;
    }
    write(ans);
    return 0;
}
/*
16
?aba?a?aaa??a?ab
134
*/
```
