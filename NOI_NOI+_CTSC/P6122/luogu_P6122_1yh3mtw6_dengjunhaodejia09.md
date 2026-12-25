这题还是要写拍呀。

考虑正常做不好做，考虑建出费用流模型。

将每一个点向四周连容量为正无穷，费用为一的边，而醒着的鼠鼠由原点连一条流量为一，费用为零的边，有物资的点向汇点连一条容量为物资数量，费用为零的边，就可以模拟鼠鼠的偷吃了。

费用流肯定是不可能的，但我们发现每次加点只用在上一个的残量网络上跑即可，试着模拟费用流。

那么我们就是要每次找最短路，每次将路径上的边容量减一，并增加容量为一的反向边。

发现第一个操作可以记录子树内的最近点，然后不断跳父亲即可，而其他的操作直接暴力跑路径即可，发现只有路径上的点以及他们的祖先子树内最短路会改变，暴力更改即可。

复杂度带一个树高，但此题是完全二叉树，所以直接这么写就可以了。
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
int n,m;
int a[200006],dep[200005],b[200005],Son[200005],Son_id[200005],ch[200005][2],fa[200005],num_ch[200005][2],num_fa[200005];
void chonggou(int id){
    Son[id]=2e9;
    Son_id[id]=-1;
    if(a[id]>0){
        Son[id]=0;
        Son_id[id]=id;
    }
    int bian0=(num_ch[id][0]>0?-1:1),bian1=(num_ch[id][1]>0?-1:1);
    if(ch[id][0]){
        if(Son_id[ch[id][0]]!=-1 && Son[ch[id][0]]+bian0<Son[id]){
            Son[id]=Son[ch[id][0]]+bian0;
            Son_id[id]=Son_id[ch[id][0]];
        }
    }
    if(ch[id][1]){
        if(Son_id[ch[id][1]]!=-1 && Son[ch[id][1]]+bian1<Son[id]){
            Son[id]=Son[ch[id][1]]+bian1;
            Son_id[id]=Son_id[ch[id][1]];
        }
    }
}
void build(int id){
    if(ch[id][0]){
        build(ch[id][0]);
    }
    if(ch[id][1]){
        build(ch[id][1]);
    }
    chonggou(id);
}
int insert(int id){
    int to=-1,Min=2e9;
    if(Son_id[id]){
        Min=Son[id];
        to=Son_id[id];
    }
    int yid=id,lu=0,yy=id;
    while(fa[id]){
        lu+=(num_fa[id]>0?-1:1);
        id=fa[id];
        if(a[id]>0){
            if(Min>lu){
                Min=lu;
                to=id;
            }
        }
        int opt=(ch[id][1]==yid);
        int bian=0;
        if(opt==0){
            bian=(num_ch[id][1]>0?-1:1);
        }else{
            bian=(num_ch[id][0]>0?-1:1);
        }
        if(lu+bian+Son[ch[id][opt^1]]<Min && ch[id][opt^1]!=0){
            Min=lu+bian+Son[ch[id][opt^1]];
            to=Son_id[ch[id][opt^1]];
        }
        yid=id;
    }
    id=yy;
    int yida=id,ytoa=to;
    while(dep[id]>dep[to]){
        num_fa[id]=num_fa[id]-1;
        num_ch[fa[id]][(ch[fa[id]][1]==id)]++;
        id=fa[id];
    }
    while(dep[id]<dep[to]){
        num_fa[to]++;
        num_ch[fa[to]][(ch[fa[to]][1]==to)]=num_ch[fa[to]][(ch[fa[to]][1]==to)]-1;
        to=fa[to];
    }
    while(fa[id]!=fa[to]){
        num_fa[id]=num_fa[id]-1;
        num_ch[fa[id]][(ch[fa[id]][1]==id)]++;
        id=fa[id];
        num_fa[to]++;
        num_ch[fa[to]][(ch[fa[to]][1]==to)]=num_ch[fa[to]][(ch[fa[to]][1]==to)]-1;
        to=fa[to];
    }
    if(id!=to){
        num_fa[id]=num_fa[id]-1;
        num_ch[fa[id]][(ch[fa[id]][1]==id)]++;
        id=fa[id];
        num_fa[to]++;
        num_ch[fa[to]][(ch[fa[to]][1]==to)]=num_ch[fa[to]][(ch[fa[to]][1]==to)]-1;
        to=fa[to];
    }
    id=yida;
    to=ytoa;
    a[to]--;
    while(dep[id]>dep[to]){
        chonggou(id);
        id=fa[id];
    }
    while(dep[id]<dep[to]){
        chonggou(to);
        to=fa[to];
    }
    while(fa[id]!=fa[to]){
        chonggou(id);
        id=fa[id];
        chonggou(to);
        to=fa[to];
    }
    chonggou(to);
    chonggou(id);
    to=fa[to];
    while(to){
        chonggou(to);
        to=fa[to];
    }
    return Min;
}
signed main(){
    // freopen("1.in","r",stdin);
    // freopen("1.out","w",stdout);
    cin>>n>>m;
    dep[1]=1;
    for(int i=1;i<=n;i++){
        cin>>a[i];
        if(i>1){
            if(ch[i/2][0]==0){
                ch[i/2][0]=i;
                fa[i]=i/2;
            }else{
                ch[i/2][1]=i;
                fa[i]=i/2;
            }
            dep[i]=dep[fa[i]]+1;
        }
    }
    build(1);
    for(int i=1;i<=m;i++){
        cin>>b[i];
    }
    int ans=0,sum=0;
    for(int i=1;i<=m;i++){
        ans+=insert(b[i]);
        cout<<ans<<' ';
    }
    return 0;
}
```
