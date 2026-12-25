咋还会双 $\log$，膜拜/bx/bx/bx。

要求支持单点翻转括号和查询区间内最长合法括号子串长度。

如果只有一次查询，那么很经典地，从左到右扫描括号串，用栈维护当前未匹配的左括号位置，同时维护最近一个无法匹配的右括号位置。每次一个右括号与某个左括号匹配成功，就得到了一个以当前右括号结尾的合法括号后缀，用它的长度更新答案。

感觉这个信息放到线段树上不是很好想，不如大力分块。

显然对每个块维护其未匹配的左括号序列，记为 $L$，未匹配的右括号序列，记为 $R$，以及块内最长合法括号子串长度，记为 $M$。显然未匹配右括号在未匹配左括号之前。

发现跨块匹配只会发生在块内未匹配右括号与前一个块匹配，或者块内未匹配左括号与后一块匹配，所以只维护 $L,R,M$ 足够支持快速合并。

发现单点修改没有什么难度，我们每次直接重构修改位置所在的块即可，难点在于查询。

维护一个全局栈，前后散块暴力加即可。对于整块，先用块内最大答案 $M$ 更新答案，然后尝试去用块内未匹配右括号 $R$ 去匹配前面留下的左括号，分两种情况：

- 前面的左括号不够匹配 $R$：显然左括号会被全部匹配完，所以用本块第一个仍未匹配的右括号的前一位去更新答案并把最近未匹配右括号位置改为本块最后一个未匹配右括号位置，然后清空全局栈。
- 前面的左括号足够匹配 $R$：这种情况下合法串可以继续向右延伸。
  
  具体来说，如果本块内还有剩余左括号，就能延伸到 $L$ 中的第一个左括号的前一位，否则可以延伸到本块右端点。

  然后删去栈中对应数量的左端点并用该右端点更新答案即可。

处理完之后把本块内的 $L$ 压入栈。散块更新答案是简单的，块长取根号就做到了 $O(q\sqrt{n})$。

::::info[code]
```cpp
#include <bits/stdc++.h>
using namespace std;
const int B=450; string s;
int n,q,cnt,opt,x,l,r,L[200005],R[200005],sum,lst,ans;
struct node{ int cnt,pos,Id; }; vector<node> V;
struct Chunk{vector<int> Rt,now; int Mx=0; }chk[200005];
void build(int Id){
    chk[Id].Rt.clear(),chk[Id].now.clear(),chk[Id].Mx=0;
    vector<int> V; int lst=L[Id]-1;
    for(int i=L[Id];i<=R[Id];i++)
        if(s[i]=='(') V.push_back(i);
        else if(V.empty()) chk[Id].Rt.push_back(i),lst=i;
        else{
            V.pop_back();
            if(V.empty()) chk[Id].Mx=max(chk[Id].Mx,i-lst);
            else chk[Id].Mx=max(chk[Id].Mx,i-V.back());
        }
    chk[Id].now=V;
} int Top(){
    node now=V.back();
    return now.Id?chk[now.Id].now[now.cnt-1]:now.pos;
} int main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin >> n >> q >> s,s=' '+s,cnt=(n+B-1)/B;
    for(int i=1;i<=cnt;i++)
        L[i]=(i-1)*B+1,R[i]=min(n,i*B),build(i);
    while(q--){
        cin >> opt; if(opt==1)
            cin >> x,s[x]=(s[x]=='('?')':'('),build((x-1)/B+1);
        else{
            cin >> l >> r,V.clear(),sum=ans=0,lst=l-1;
            int x=l; while(x<=r){
                int Id=(x-1)/B+1;
                if(x==L[Id] && R[Id]<=r){
                    ans=max(ans,chk[Id].Mx);
                    int LST=sum,k=min((int)chk[Id].Rt.size(),LST),K=k;
                    while(K){
                        int Mnu=min(K,V.back().cnt);
                        V.back().cnt-=Mnu,sum-=Mnu,K-=Mnu;
                        if(V.back().cnt==0) V.pop_back();
                    } int Ed;
                    if((int)chk[Id].Rt.size()>LST){
                        Ed=chk[Id].Rt[LST]-1;
                        ans=max(ans,Ed-lst);
                        lst=chk[Id].Rt.back();
                    }else{
                        Ed=chk[Id].now.empty()?R[Id]:chk[Id].now.front()-1;
                        if(!sum) ans=max(ans,Ed-lst);
                        else ans=max(ans,Ed-Top());
                    } if(!chk[Id].now.empty()){
                        V.push_back({(int)chk[Id].now.size(),0,Id});
                        sum+=(int)chk[Id].now.size();
                    } x=R[Id]+1;
                }else{
                    if(s[x]=='(') V.push_back({1,x,0}),sum++;
                    else{
                        if(!sum){ lst=x,x++; continue; }
                        int K=1; while(K){
                            int Mnu=min(K,V.back().cnt);
                            V.back().cnt-=Mnu,sum-=Mnu,K-=Mnu;
                            if(V.back().cnt==0) V.pop_back();
                        } if(!sum) ans=max(ans,x-lst);
                        else ans=max(ans,x-Top());
                    } x++;
                }
            } cout << ans << '\n';
        }
    } return 0;
}
```

::::
从分块的角度来说好像评不到紫？不管了。
