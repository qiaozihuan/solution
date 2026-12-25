先考虑静态怎么做。建字典树，字典树上每个节点存所有经过这个点的字符串编号。查询相当于走到询问字符串 $p$ 的第 $k$ 位所在的字典树节点，通过二分求出有多少个字符串编号在 $[L,R]$ 之间即可。

但是带修啊，怎么办？

根号重构！！！

先将一下根号重构是什么。简单来讲对于时间分块，每次处理当前时间块的所有操作，跨块时重构。

放在本题里就是跨块时重新建字典树，在这个块的字典树上查询答案。但修改可能会影响到答案，于是我们再计算一下每一个修改对答案的影响就做完了。时间复杂度：$O(\frac{mS}{B}+mB+mlogn+Q)$，其中 $S=\sum_{i=1}^n |s_i|,Q=\sum_{i=1}^m |p_i|$。

代码如下：
```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,cnt;
string s[200005];
int ch[200005][30];
vector<int> v[200005];
struct node{
    int op,i,j,k,l,r;
    string q;
}qu[200005];
int Ans[200005];
inline void insert(string s,int id){
    int p=0;
    v[p].push_back(id);
    for(int i=0;i<s.size();i++){
        int c=s[i]-'a';
        if(!ch[p][c]) ch[p][c]=++cnt;
        p=ch[p][c];
        v[p].push_back(id);
    }
}
//求答案
inline int getans(int k,int l,int r,string s){
    int p=0;
    for(int i=0;i<k;i++){
        int c=s[i]-'a';
        if(!ch[p][c]) return 0;
        p=ch[p][c];
    }
    auto st=lower_bound(v[p].begin(),v[p].end(),l),ls=upper_bound(v[p].begin(),v[p].end(),r);
    return ls-st;
}
//求LCP
inline int getpos(string s1,string s2){
    int p=0,n=min(s1.size(),s2.size());
    while(p<n&&s1[p]==s2[p]) p++;
    return p;
}
inline void solve(int &q){
    //重建树字典树
    for(int i=0;i<=cnt;i++){
        for(int j=0;j<26;j++){
            ch[i][j]=0;
        }
        v[i].clear();
    }
    cnt=0;
    for(int i=1;i<=n;i++){
        insert(s[i],i);
    }
    for(int i=1;i<=q;i++){
        if(qu[i].op==2) Ans[i]=getans(qu[i].k,qu[i].l,qu[i].r,qu[i].q);
    }
    //计算修改对答案的影响
    for(int i=1;i<=q;i++){
        if(qu[i].op==1){
            int x=qu[i].i,y=qu[i].j;
            for(int j=i+1;j<=q;j++) {
                if(qu[j].op!=2) continue;
                bool inx=(qu[j].l<=x&&x<=qu[j].r);
                bool iny=(qu[j].l<=y&&y<=qu[j].r);
                if(!inx&&!iny) continue;
                int fx=(getpos(qu[j].q,s[x])>=qu[j].k);
                int fy=(getpos(qu[j].q,s[y])>=qu[j].k);
                if(inx) Ans[j]+=fy-fx;
                if(iny) Ans[j]+=fx-fy;
            }
            swap(s[x],s[y]);
        }
    }
    for(int j=1;j<=q;j++){
        if(qu[j].op==2) cout<<Ans[j]<<"\n";
    }
    q=0;
}
signed main(){
    cin>>n>>m;
    int bk=sqrt(m);
    for(int i=1;i<=n;i++){
        cin>>s[i];
    }
    int q=0;
    for(int i=1;i<=m;i++){
        cin>>qu[++q].op;
        if(qu[q].op==1){
            cin>>qu[q].i>>qu[q].j;
        }else{
            cin>>qu[q].q>>qu[q].k>>qu[q].l>>qu[q].r;
        }
        if(q>=bk) solve(q);
    }
    if(q) solve(q);
    return 0;
}
```
