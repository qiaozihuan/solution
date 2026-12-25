赛时由于脑残，特判一个长度为奇数的串是否除了中间全相等写成了判回文串于是喜提 $45$ 分。不得不说，没爆零是运气真好。

首先注意到一下事实：

- 最优拆分一定满足，每个子序列里恰好出现两种字符。证明显然，若只有一种不合法，$\geq 3$ 中一定可以继续拆。

- 进一步，最优的划分中一定有一种字符只出现一次，证明同理。

- 根据上一步结论，我们可以得到，所有不合法的串一定形如：全相等；或者长度为奇数且除了中间全相等。

- 最多只有一个子序列长度大于 $2$。可以反正然后发现更优。

于是考虑贪心。从小到大枚举每一位，找到后面出现次数最多的那种字符匹配。这个证明可能比较陶，不过感性理解还是很显然的。

维护过程也很陶，具体来说，有一下几种情况。

设 $t$ 表示当前位以及之后尚未被匹配的位形成的字符串。

- 只剩两种字符，且有一种只出现一次：只能全取。

- 只剩两种字符，且有一种字符出现次数为 $2$：分类讨论是哪一种出现 $2$ 次，然后一定有一个可以匹配使得匹配完的串还合法。

- 只剩三种字符，且当前这位只出现一次，还有一种字符也只出现一次：跟上面那个类似。


以上过程可以对每种字符开个 ```set``` 再开个树状数组维护每个位前面还没匹配掉的位数维护。细节过多了。

喜提最劣解。

```cpp
#include <bits/stdc++.h>
#define il inline
using namespace std;
const int N=1e5+5;
int sid,T,n,m,ck,a[N],k,in[26];char s[N];
int tree[N];
il void add(int x,int v){while(x<=n) tree[x]+=v,x+=(x&-x);}
il int get(int x){int ret=0;while(x) ret+=tree[x],x-=(x&-x);return ret;}
set<int> t[26],cur;
vector<int> e[N];
int x,y,z,u,v,w,p;
int main(){
    scanf("%d%d",&sid,&T);
    while(T--){
        scanf("%d%s",&n,s+1);
        ck=1;for(int i=1;i<n;++i) ck&=(s[i]==s[i+1]);
        if(ck){puts("Shuiniao");continue;}
        if(n&1){
            ck=1;
            for(int i=1;i<(n>>1);++i) ck&=(s[i]==s[i+1]);
            for(int i=1;i<=(n>>1);++i) ck&=(s[i]==s[n-i+1]);
            if(ck){puts("Shuiniao");continue;}
        }
        m=0;for(int i=1;i<=n;++i) e[i].clear(),tree[i]=0;
        for(int i=0;i<26;++i) in[i]=0,t[i].clear();cur.clear();
        for(int i=1;i<=n;++i) ++in[s[i]-'a'],t[s[i]-'a'].insert(i),cur.insert(i);
        for(int i=1;i<=n;++i) add(i,1);
        for(int i=1;i<=n;++i){
            if(cur.find(i)==cur.end()) continue;
            ++m,k=cur.size();
            x=0,y=n;for(int j=0;j<26;++j) if(in[j]) ++x,y=min(y,in[j]);
            if((x==2 && y==1) || cur.size()<=3){
                for(int z:cur) e[m].push_back(z);
                break;
            }
            u=-1;for(int j=0;j<26;++j) if(j!=s[i]-'a' && (u<0 || in[j]>in[u])) u=j;
            v=s[i]-'a';
            if(x==2 && y<=2 && in[v]<=2){
                p=0,z=*(--t[v].end());int rk=get(z);
                w=*t[u].begin();
                if(!(k&1) || rk-2-(w<z)!=(k-3)/2) p=w;
                else{
                    w=*(--t[u].end());
                    if(!(k&1) || rk-2-(w<z)!=(k-3)/2) p=w;
                }
                e[m].push_back(i),e[m].push_back(p);
                cur.erase(i),cur.erase(p),t[v].erase(i),t[s[p]-'a'].erase(p);
                add(i,-1),add(p,-1),--in[v],--in[s[p]-'a'];
                continue;
            }
            if(x==2 && y<=2 && in[u]<=2){
                p=0,z=*t[u].begin(),w=*(--t[u].end());
                if(!(k&1) || get(w)-3!=(k-3)/2) p=z;
                else if(!(k&1) || get(z)-2!=(k-3)/2) p=w;
                e[m].push_back(i),e[m].push_back(p);
                cur.erase(i),cur.erase(p),t[v].erase(i),t[s[p]-'a'].erase(p);
                add(i,-1),add(p,-1),--in[v],--in[s[p]-'a'];
                continue;
            }
            if(x==3 && t[v].size()==1){
                w=n;for(int j=0;j<26;++j) if(in[j] && j!=v) w=min(w,in[j]);
                if(w<=1){
                    p=0,z=0;
                    for(int j=0;j<26;++j) if(j!=v && in[j]==1){z=*t[j].begin();break;}
                    int rk=get(z);
                    w=*t[u].begin();
                    if(!(k&1) || rk-2-(w<z)!=(k-3)/2) p=w;
                    else{
                        w=*(--t[u].end());
                        if(!(k&1) || rk-2-(w<z)!=(k-3)/2) p=w;
                    }
                    e[m].push_back(i),e[m].push_back(p);
                    cur.erase(i),cur.erase(p),t[s[i]-'a'].erase(i),t[s[p]-'a'].erase(p);
                    add(i,-1),add(p,-1),--in[v],--in[s[p]-'a'];
                    continue;
                }
            }
            p=*t[u].begin();
            e[m].push_back(i),e[m].push_back(p);
            cur.erase(i),cur.erase(p),t[s[i]-'a'].erase(i),t[s[p]-'a'].erase(p);
            add(i,-1),add(p,-1),--in[v],--in[s[p]-'a'];
        }
        puts("Huoyu");
        printf("%d\n",m);
        for(int i=1;i<=m;++i){
            printf("%d ",e[i].size());
            ck=1;for(int j=0;j<e[i].size();++j) ck&=(e[i][j]==e[i][e[i].size()-1-j]);
            for(int x:e[i]) printf("%d ",x);puts("");
        }
    }
    return 0;
}
```
