$\dfrac 32n$ 的长度限制直觉上可能会引出“用 $3$ 个字符表示原串 $2$ 个字符”之类的直接映射做法，但实际实现的话大概率会遇到许多比较麻烦的边界和分讨。

这里，标程使用另一种比较反直觉但意外清晰且简单的做法。

翻译一下“不存在三个连续的相同字符”，实际上等价于“所有相同字符连续段长度为 $1$ 或 $2$”。

这样就可以把原串的字符映射为新串的同字符连续段长度。只要把出现较多的字符映射为长度 $1$ 的连续段，出现较少的字符映射为长度 $2$ 的连续段就可以满足新串的长度不超过 $\dfrac 32n$。

由于第一个字符实际上是自由的，所以可以通过第一个字符判断原串哪种字符更多。

```cpp
#include<bits/stdc++.h>
using namespace std;
int main(){
    int t,r;
    cin>>t>>r;
    while(t--){
        int n;
        cin>>n;
        string s;
        cin>>s;
        if(r==1){
            string s1,s2;
            int c=0;
            for(auto it:s) {
                if(it=='0'){
                    s1+='0'+c;
                    s2+='1'-c;
                    s2+='1'-c;
                } else {
                    s1+='0'+c;
                    s1+='0'+c;
                    s2+='1'-c;
                }
                c^=1;
            }
            cout<<min(s1.length(),s2.length())<<endl;
            if(s1.length()>s2.length()){
                cout<<s2<<endl;
            } else {
                cout<<s1<<endl;
            }
        }
        else{
            s+='2';
            string ans;
            for(int i=0;i<n;i++){
                if(s[i]!=s[i+1]){
                    ans+=s[0];
                }
                else {
                    ans+=('0'+'1'-s[0]);
                    i++;
                }
            }
            cout<<ans.length()<<endl;
            cout<<ans<<endl;
        }
    }
}
```
