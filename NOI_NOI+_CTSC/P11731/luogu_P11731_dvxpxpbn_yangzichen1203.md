**在线 $O\left(\dfrac{n^3}{w}\right)$ 做法。**

做 <https://uoj.ac/contest/94/problem/934> 时 zesqwq 给出的高妙做法，学习一下。

显然维护差分后的值，则操作 $1,2$ 只会产生均摊 $O(n+q)$ 次单点修改。

考虑维护每个位置被哪些位置消过。

修改时找到被当前修改位置消过的所有位置。用主元位置最靠后的位置去消其他位置，这样主元均不会改变。

注意需要优先使用零元，所以消空后不要丢掉。

时间复杂度 $O\left(\dfrac{n^3}{w}\right)$：[轻松通过](https://www.luogu.com.cn/record/306456225)。

bonus：[超级加强版](https://qoj.ac/contest/1905/problem/10131)。

:::success[Code]
```cpp
#include<bits/stdc++.h>
#define For(i,j,k) for(int i=(j);i<=(k);i++)
#define dFor(i,j,k) for(int i=(j);i>=(k);i--)
using namespace std;
#define MAXN 2005
int n,m,q;
bitset<MAXN> a[MAXN],f[MAXN],d[MAXN];
int piv[MAXN],pos[MAXN];
bool emp[MAXN];
bitset<MAXN> tran(string s){
    bitset<MAXN> b;
    For(i,0,m-1){
        b[i]=s[i]-'0';
    }
    return b;
}
void insert(int k){
    pos[k]=m;
    For(i,0,m-1){
        if(!f[k][i]) continue ;
        int j=piv[i];
        if(!j){
            piv[i]=k;
            pos[k]=i;
            return ;
        }
        f[k]^=f[j];
        d[k]^=d[j];
    }
}
void modify(int x,bitset<MAXN> b){
    bitset<MAXN> now=a[x]^b;
    if(now.none()) return ;
    int k=-1;
    For(i,1,n){
        if(d[i][x]&&(k==-1||pos[i]>pos[k])){
            k=i;
        }
    }
    For(i,1,n){
        if(i!=k&&d[i][x]){
            f[i]^=f[k];
            d[i]^=d[k];
        }
    }
    if(pos[k]<m){
        piv[pos[k]]=0;
    }
    f[k]^=now;
    insert(k);
    a[x]=b;
}
void query(){
    bitset<MAXN> ans;
    For(i,0,m-1){
        if(ans[i]) continue ;
        if(piv[i]){
            ans^=f[piv[i]];
        }
    }
    For(i,0,m-1){
        cout<<ans[i];
    }
    cout<<'\n';
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin>>n>>m>>q;
    For(i,1,n){
        string s;
        cin>>s;
        a[i]=tran(s);
    }
    dFor(i,n,1){
        a[i]^=a[i-1];
        f[i]=a[i];
        d[i][i]=1;
        insert(i);
    }
    while(q--){
        int op;
        cin>>op;
        if(op==1){
            int l,r;
            cin>>l>>r;
            string s;
            cin>>s;
            bitset<MAXN> w=tran(s);
            modify(l,a[l]^w);
            emp[l]=0;
            if(r!=n){
                modify(r+1,a[r+1]^w);
                emp[r+1]=0;
            }
        }else if(op==2){
            int l,r;
            cin>>l>>r;
            string s;
            cin>>s;
            bitset<MAXN> w=tran(s);
            bitset<MAXN> L,R;
            For(i,1,l-1){
                L^=a[i];
            }
            if(r!=n){
                R=L;
                For(i,l,r+1){
                    R^=a[i];
                }    
            }
            modify(l,L^w);
            emp[l]=0;
            if(r!=n){
                modify(r+1,R^w);
                emp[r+1]=0;
            }
            For(i,l+1,r){
                if(emp[i]) continue ;
                modify(i,bitset<MAXN>(0));
                emp[i]=1;
            }
        }else{
            query();
        }
    }
    return 0;
}
```

:::
