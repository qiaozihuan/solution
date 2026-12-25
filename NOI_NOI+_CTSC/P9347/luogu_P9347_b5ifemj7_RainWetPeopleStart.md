## 题解

某机构原题场 T2，赛时判错了 $p_1=2$，$p_2=1$ 的 case 导致没有场切，只得了 $n\le 4$ 和 $L\ge n+1$ 得分，~~菜死了~~。

分 $n\le 3$ 和 $n\ge 4$ 讨论。

### $n\le 3$

对 $n=1,2$ 直接做即可。

对 $n=3$，发现合法操作只有 $(1,2,3)$ 枚举做几次直接模拟即可。

### $n\ge 4$

首先，先考虑 $p_1=1$ 的情况如何做。

对于一个元素 $i$，设当前其出现的位置为 $c_i$，若 $c_i\neq i$，则做操作 $(1,i,c_i)$  即可将元素 $i$ 归位。

从小到大枚举 $i$，并依次归位即可。

设 $k$ 个元素满足 $p_i=i$，则此时我们最多需要 $\max(0,n-k-1)$ 次操作去完成排序。（因为最后一次操作会将两个元素归位）

令 $f(k)=\max(0,n-k-1)$。

考虑如何把 $1$ 挪到最左边。

如果 $c_1=n$，无解。因为想换出去需要 $p_k=1$，此时 $p_i>p_k$，则交换的是 $i,j$ ，故无解。

如果 $c_1=1$ 不用考虑。

如果存在 $j$ 满足 $j>c_i\wedge p_1>p_j$ 则做一次 $(1,c_1,j)$ 即可，操作次数小于 $1+f(1)\le n$。

否则，推广一下，若存在 $j_1,j_2$  满足 $j_1<c_1\wedge j_2>c_1\wedge p_{j_1}>p_{j_2}$，考虑把 $j_1$ 换到位置 $1$ 再沿用上面做法，发现做 $(1,j_1,c_1)$ 即可，操作数小于 $1+1+f(1)\le n$。

否则，$c_1$ 左边是 $[2,c_1]$ 的排列，右边是 $[c_1+1,n]$ 的排列。先 $(1,c_{c_1},c_1)$ 将 $c_1$ 换到最左边，再找到一个在 $[2,c_1]$ 范围的元素，把它换到右边（做 $(1,2,n)$）即可，这样沿用上面做法即可，发现 $c_1$ 会被换到位置 $c_1$ 故操作数小于 $1+1+1+f(2)\le n$。

发现还要判一种情况（上述方案在此失效），$p_1=2,p_2=1$。

若此时对 $i\in [3,n]$ 有 $p_i=i$，写个搜发现至少要做 $5$ 次操作，则 $n=L=4$ 时输出 $-1$ 其他直接输出即可。

否则，从左往右扫，找到第一个不满足 $p_i=i$ 的元素（$p_i>i$），做 $(1,2,i)$ 把 $p_1$ 换走，做 $(1,2,i)$  把 $p_i$ 换到第 $1$ 个，这时，一定有 $j\in[i+1,n]$ 满足 $p_j=i$，沿用上面做法即可。发现 $2$ 会被换到第 $2$ 个位置，故操作数小于 $1+1+1+f(2)\le n$。

## 代码


```cpp
#include<bits/stdc++.h>
#define pii pair<int,int>
#define mk make_pair
#define fi first
#define se second
using namespace std;
const int N=2e6+10;
int n;
int p[N];int L;
bool ok=0;
bool chk(){
    for(int i=1;i<=n;i++) if(p[i]!=i) return 0;return 1;
}int op[N][3];
int t[N];
int opt=0;
void add(int x,int y,int z){
    ++opt;op[opt][0]=x,op[opt][1]=y,op[opt][2]=z;
    if(p[x]>p[z]) swap(p[x],p[y]);
    else swap(p[y],p[z]);
}
void m1(){
    int ps=0;for(int i=1;i<=n;i++) if(p[i]==1) ps=i;
    pii mn=mk(0x3f3f3f3f,0);
    for(int i=ps+1;i<=n;i++) mn=min(mn,mk(p[i],i));
    if(p[1]>mn.fi){
        add(1,ps,mn.se);
    }else{
        pii mx=mk(0,0);
        for(int i=1;i<=ps-1;i++) mx=max(mx,mk(p[i],i));
        if(mx.fi<mn.fi){
            if(p[1]==2&&p[2]==1){
                int fla=0;
                int fl=1;
                for(int i=3;i<n;i++){
                    if(p[i]!=i){
                        fla=i;break;
                    }
                }for(int i=3;i<=n;i++){
                    if(p[i]!=i) fl=0;
                }
                if(fla!=0&&fl==0){
                    int vl=p[fla];
                    add(1,2,fla);add(1,2,fla);
                    int tmp=0;
                    for(int i=fla+1;i<=n;i++){
                        if(p[i]<vl){
                            tmp=i;break;
                        }
                    }assert(fla!=n);
                    add(1,fla,tmp);
                }else{
                    add(1,2,3);add(1,2,4);add(1,2,3);add(1,3,4);
                }
            }
            else{
                if(p[1]==2){
                    int pos=0;
                    for(int i=1;i<=ps-1;i++) if(p[i]==ps) pos=i;
                    add(1,pos,ps);
                }
                for(int i=1;i<=ps-1;i++){
                    if(p[i]<p[1]){
                        add(1,i,n);break;
                    }
                }
            }
        }else{
            bool fla=0;int pos=0;
            for(int i=1;i<=ps-1;i++) if(p[i]==ps) fla=1,pos=i;
            if(fla){
                add(1,pos,ps);
            }else{
                for(int i=1;i<=n;i++){
                    t[i]=0;
                }for(int i=ps+1;i<=n;i++) t[p[i]]=i;
                for(int i=1;i<=ps-1;i++){
                    if(fla) break;
                    if(p[i]<p[1]&&t[i]!=0){
                        fla=1;
                        add(1,i,t[i]);
                    }
                }if(!fla) add(1,mx.se,ps);
            }
        }for(int i=ps+1;i<=n;i++){
            if(p[i]<p[1]){
                add(1,ps,i);break;
            }
        }
    }
}
bool work(){//n-2
    opt=0;
    if(p[n]==1) return 0;
    int mn=n+1,mx=0;
    if(p[1]!=1) m1();
    for(int i=1;i<=n;i++) t[i]=0;
    for(int i=1;i<=n;i++) t[p[i]]=i;
    for(int i=2;i<=n;i++){
        if(t[i]==i) continue;
        swap(t[p[i]],t[i]);
        add(1,i,t[p[i]]);
    }
    if(opt>L) return 0;
    if(!chk()) return 0;
    return 1;
}bool work3(){
    opt=0;
    if(chk()) return 1;
    for(int i=1;i<=L;i++){
        add(1,2,3);
        if(chk()) return 1;
    }return 0;
}
void slv(){
    cin>>n>>L;
    for(int i=1;i<=n;i++) cin>>p[i];
    if(n<=3){
        if(n==3){
            if(work3()){
                cout<<opt<<'\n';
                for(int i=1;i<=opt;i++){
                    for(int j=0;j<=2;j++) cout<<op[i][j]<<' ';
                    cout<<'\n';
                }
            }else{
                cout<<-1<<'\n';
            }
        }else{
            opt=0;
            if(chk()) cout<<0<<'\n';
            else cout<<-1<<'\n';
        }
        return ;
    }
    if(work()){
        cout<<opt<<'\n';
        for(int i=1;i<=opt;i++){
            for(int j=0;j<=2;j++) cout<<op[i][j]<<' ';
            cout<<'\n';
        }
        
    }else{
        cout<<-1<<'\n';
    }
}
int main(){
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    int t;cin>>t;while(t--) slv();
    cout.flush();cout.flush();
}
```
