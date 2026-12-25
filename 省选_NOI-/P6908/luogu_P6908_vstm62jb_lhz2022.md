考虑一个看上去很假的贪心。

首先直接把所有字符串按照长度排序，从小到大贪心向两个栈加入字符串。令这两个栈的栈顶元素是 $A,B$，现在加入字符串 $S$。

分类讨论：

1. 如果都不能加入，直接无解。

2. 如果只能加入一个，直接加入。

3. 如果都能加入，我们发现这个很不好办，因为当前的决策会影响后面。

一般情况下想到 3 这里说明这个贪心假掉了，但是我们可以另辟蹊径，开第三个栈 $C$，代表同时可以加入这两个栈的所有元素。

然后重新分类讨论：

1. 如果都不能加入，直接无解。

2. 只要能加入 $C$，直接加入。

3. 如果只能加入 $A,B$ 中的一个，直接加入，然后把 $C$ 加入到另一个里面。

4. 如果不能加入 $C$，但是同时能加入 $A,B$，任意选择一个加入。无论我们选择加入哪个，最后的状态都是一样的。

然后你会发现这个很对，然后就做完了。

:::info[代码]

```cpp
#include <bits/stdc++.h>
using namespace std;
#define N 5007
string s[N];
int n;
bool cmp(string &a,string &b){
    return a.size()<b.size();
}

bool iss(string &b,string &a){
    //a subseq b

    int n=a.size(),m=b.size();
    int i=0,j=0;
    for(;i<m;++i){
        if(j<n&&b[i]==a[j]){
            ++j;
        }
    }
    return j==n;
}

string stk1[N],stk2[N],stk3[N];
int tp1,tp2,tp3;
string U;

signed main(){
    cin>>n>>U;
    for(int i=1;i<=n;++i){
        cin>>s[i];
        if(!iss(U,s[i])){
            cout<<"impossible\n";
            return 0;
        }
    }
    sort(s+1,s+n+1,cmp);
    for(int i=1;i<=n;++i){
        //cout<<s[i]<<'\n';
        if(!tp3){
            int o1=!tp1||iss(s[i],stk1[tp1]),o2=!tp2||iss(s[i],stk2[tp2]);
            //cout<<o1<<' '<<o2<<'\n';
            if(o1&&o2){
                stk3[++tp3]=s[i];
            }
            else if(o1){
                stk1[++tp1]=s[i];
            }
            else if(o2){
                stk2[++tp2]=s[i];
            }
            else{
                cout<<"impossible\n";
                return 0;
            }
        }
        else{
            int o1=tp1||iss(s[i],stk1[tp1]),o2=tp2||iss(s[i],stk2[tp2]),o3=iss(s[i],stk3[tp3]);
            //cout<<o1<<' '<<o2<<' '<<o3<<'\n';
            if(o3){
                stk3[++tp3]=s[i];
            }
            else if(o1||o2){
                if(o1){
                    for(int j=1;j<=tp3;++j){
                        stk2[++tp2]=stk3[j];
                    }
                    stk1[++tp1]=s[i];
                    tp3=0;
                }
                else{
                    for(int j=1;j<=tp3;++j){
                        stk1[++tp1]=stk3[j];
                    }
                    stk2[++tp2]=s[i];
                    tp3=0;
                }
            }
            else{
                cout<<"impossible\n";
                return 0;
            }
        }
    }
    for(int j=1;j<=tp3;++j){
        stk2[++tp2]=stk3[j];
    }
    cout<<tp1<<' '<<tp2<<'\n';
    for(int i=1;i<=tp1;++i){
        cout<<stk1[i]<<'\n';
    }
    for(int i=1;i<=tp2;++i){
        cout<<stk2[i]<<'\n';
    }

}
```


:::
