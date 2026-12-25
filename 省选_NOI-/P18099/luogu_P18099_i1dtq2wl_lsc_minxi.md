由于多出了 $\lfloor \frac{n}{2}\rfloor$ 的空间，所以考虑通过一个或两个数字来表示 $0$ 和 $1$。每次交替使用 $0/1$ 以表示当前的二进制位。

具体的，用一个数字表示 $0$ 与 $1$ 中的较多者，两个数字表示较少者，每次交替使用 $0/1$，如果构造出的串 $S$ 对于 $i$ 有 $S_i \ne S_{i+1}$，那么说明 $i$ 与 $i+1$ 表示的不是原串的同一位。现在还需要向第二个人传递 $0$ 和 $1$ 中谁是较多者，可以让 $S$ 的第一位用原串的第一位，然后可以通过 $S_1$ 和 $S_2$ 判断出该信息。

:::success[Code]
```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;

#define ll long long 
#define the_end return 0;

namespace A{
    int n,cnt;
    string str;

    inline void solve(){
        cin>>n>>str;
        cnt=0;
        str=" "+str;
        for(int i=1;i<=n;i++){
            if(str[i]=='0') cnt++;
        }
        int tmp=0;
        if(cnt>n-cnt) tmp=1;
        
        string ans="";
        for(int i=1,opt=str[1]-'0';i<=n;i++){
            if(tmp==str[i]-'0'){
                ans+=char(opt+'0');
                ans+=char(opt+'0');
            }
            else{
                ans+=char(opt+'0');
            }
            opt^=1;
        }

        cout<<ans.size()<<endl<<ans<<endl;
    }
}

namespace B{
    int n;
    string str;
    inline void solve(){
        cin>>n>>str;
        str=" "+str;
        string ans="";
        int tmp=0;
        if(str[1]==str[2] && str[1]=='1' || str[1]!=str[2] && str[1]=='0'){
            tmp=1;
        }
        for(int i=1;i<=n;){
            if(str[i]==str[i+1]){
                ans+=char(tmp+'0');
                i+=2;
            }
            else {
                ans+=char((tmp^1)+'0');
                i++;
            }
        }

        cout<<ans.size()<<endl<<ans<<endl;
    }
}

int main(){
    // ios::sync_with_stdio(false);
    // cin.tie(0),cout.tie(0);
    
    int _,opt;
    cin>>_>>opt;
    while(_--){
        if(opt==1){
            A::solve();
        }
        else {
            B::solve();
        }
    }

    the_end
}
```
:::
