**数据随机**。

考虑任意两个后缀比字典序，完全相同的前缀不会太长，直接把这些后缀保留前 $10$ 个位置，把这些串建个 trie 出来就可以求排名了。

```cpp
#include <bits/stdc++.h>
#define ll long long
#define ull unsigned long long
using namespace std;
namespace Manaka_Ao{
    #define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<20,stdin),p1==p2)?EOF:*p1++)
    char buf[1<<20],*p1=buf,*p2=buf;
    inline int read(){
        int ans=0,w=1;
        char ch=getchar();
        while(ch<48||ch>57){
           if(ch=='-')w=-1;
           ch=getchar();
        }
        while(ch>=48&&ch<=57){
           ans=(ans<<1)+(ans<<3)+ch-48;
           ch=getchar();
        }
        return w*ans;
    }
    char gc(){
        char ch=getchar();
        while(ch<'a'||ch>'z')ch=getchar();
        return ch;
    }
    const int N=1000005;
    int Q;
    char s[N];
    int n;
    const int B=10;
    struct edge{
        int to;
        int next;
        int w;
    }ed[N*B];
    int h[N*B];
    int cnt;
    void add(int x,int y,int w){
        ed[++cnt]={y,h[x],w};
        h[x]=cnt;
    }
    int son(int x,int c){
        for(int i=h[x];i;i=ed[i].next){
            int v=ed[i].to;
            int w=ed[i].w;
            if(w==c)return v;
        }
        return 0;
    }
    int pos[N],sum[N*B],tot[N*B],fa[N*B];
    int tim;
    int ask(int x){
        int ans=0;
        while(x){
            int f=fa[x];
            int p=0;
            for(int i=h[f];i;i=ed[i].next){
                int v=ed[i].to;
                if(v==x){p=ed[i].w;break;}
            }
            ans+=tot[f];
            for(int i=h[f];i;i=ed[i].next){
                if(ed[i].w<p)ans+=sum[ed[i].to];
            }
            x=f;
        }
        return ans;
    }
    signed main(){
        Q=read();
        while(Q--){
            int opt=read();
            if(opt==1){
                char c=gc();
                s[++n]=c;
                pos[n]=0;
                ++tot[0];
                for(int i=n;i>max(0,n-B);i--){
                    int wz=pos[i];
                    if(!son(wz,c-'a'+1)){
                        ++tim;
                        fa[tim]=wz;
                        add(wz,tim,c-'a'+1);
                    }
                    --tot[pos[i]];
                    pos[i]=son(wz,c-'a'+1);
                    ++sum[pos[i]],++tot[pos[i]];
                }
            }else{
                int x=read();
                cout<<ask(pos[x])+1<<'\n';
            }
        }
        return 0;
    }
}
signed main(){
    Manaka_Ao::main();
    return 0;
}
```
