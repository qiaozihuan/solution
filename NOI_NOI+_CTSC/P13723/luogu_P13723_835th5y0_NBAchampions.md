首先找到子串就是 AC 自动机要做的东西，观察到还需要判断两个大学出现是否相等，那么没有什么别的办法，只能和哈希，对于每一对关系随一个权值，把正的和负的分别加到两个大学上，那么就直接在 fail 树上维护到根路径上的哈希值之和，直接查询看和是不是零就可以。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define rep(i,l,r) for(int i=(l);i<=(r);i++)
#define per(i,r,l) for(int i=(r);i>=(l);i--)
#define gt(t,p) get<p>(t)
#define N 1001114
mt19937 rd(time(0));
int n,m,k,tot,lst[N],p[N],tt,sum;
bool op[N];
string ss[N];
struct stu{int vis[27],fil,op;}t[N];
inline int chg(char c){if(c>='a')return c-'a';return 26;}
void build(string s,int id){
    int l=s.size(),nw=0;
    rep(i,0,l-1){
        if(!t[nw].vis[chg(s[i])]){
            t[nw].vis[chg(s[i])]=++tot;
        }
        nw=t[nw].vis[chg(s[i])];
    }
    lst[id]=nw;
}
void fail(){
    queue<int>q;
    rep(i,0,26){
        if(t[0].vis[i]){
            t[t[0].vis[i]].fil=0;
            q.push(t[0].vis[i]);
        }
    }
    while(!q.empty()){
        int x=q.front();q.pop();
        p[++tt]=x;
        rep(i,0,26){
            if(t[x].vis[i]){
                t[t[x].vis[i]].fil=t[t[x].fil].vis[i];
                q.push(t[x].vis[i]);
            }
            else t[x].vis[i]=t[t[x].fil].vis[i];
        }
    }
}
signed main(){
    ios::sync_with_stdio(0);cin.tie(0);
    cin>>n>>m>>k;
    string tsao;
    getline(cin,tsao);
    rep(i,1,n)getline(cin,ss[i]),build(ss[i],i);
    t[0].fil=0;fail();
    rep(i,1,m){
        int u,v,w;
        cin>>u>>v;w=rd();
        t[lst[u]].op+=w;t[lst[v]].op-=w;
    }
    rep(i,1,tt){t[p[i]].op+=t[t[p[i]].fil].op;}
    getline(cin,tsao);
    while(k--){
        sum=0;
        string s;
        getline(cin,s);
        int l=s.size(),nw=0;
        rep(i,0,l-1){
            nw=t[nw].vis[chg(s[i])];
            sum+=t[nw].op;
        }
        if(sum)cout<<"no\n";else cout<<"yes\n";
    }
    return 0;
}
```
