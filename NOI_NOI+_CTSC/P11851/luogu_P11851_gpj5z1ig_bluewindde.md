每个字符会被统计两次，则 `X` `Y` 的数量分别为 $X = a+\frac c 2, Y = b+\frac c 2$。因此 $c$ 必须是偶数。

记 $n = X + Y = a + b + c$，如果 `XX` `YY` `XY` 中任意两种串的出现次数满足条件，显然剩余一种串的出现次数也满足条件。又由于字符可以交换，不妨 $X \geqslant Y$，考虑让 `XY` `YY` 两种串的出现次数满足条件。

特殊性质：如果 $b = 0, 2a \geqslant c$，则可以将 `X` 插入到 `Y` 之间，形如 `XX...X Y XX...X Y ... Y XX...X Y`，答案为 $\lceil \frac X Y \rceil$。

得到将一些 `X` 的连续段插入一些 `Y` 相关的结构，并最大化 `X` 连续段数量的构造思路，接下来手玩一些结构。（标 * 的位置是串 `XY` 的出现位置）

```
XX...X YXYXY..XY XX...X
     *            *
```

使用形如 `YXYXY` 的东西，让其左右两段连续的 `X` 各贡献两个 `XY`。为了最大化 `X` 的连续段数，在 `X` 足够多时，可以直接改为：

```
XX...X YXY XX...X
     *     *
```

考虑：

```
XX...X YXYYXY...YXY XX...X
     *   ** *   *   *
```

使用形如 `YXYYXY` 的东西，让其左右两段连续的 `X` 各贡献两个 `XY`，同时两个 `YXY` 之间贡献两个 `XY`。这明显不如直接用一个 `YXY` 分隔，因为这相当于强制本来可以填 `X` 连续段的地方不填，但是这说明 `X` 不够用时（每个 `X` 连续段需要至少两个 `X` 以保证分割符之间互不干扰），让一些段不填东西不会使构造出错。

考虑：

```
XX...X YY...Y XX...X
     *        *
```

使用 `Y` 连续段分隔 `X` 连续段，贡献两个 `XY`。这不如用一个 `Y` 分隔，原理同上，但是再次说明让一些段不填东西不会使构造出错。

这样说明了 `XY` `YY` 的限制是独立的，因为用 `Y` 相关结构作分隔符可以随意组合。也就是说只需要考虑 `YY` 的限制，而且这时只需要考虑 `Y` `YXY` 两种结构。`XY` 的数量恰好是两倍的分隔符（`Y` 和 `YXY`）数量。

开始构造：

- 段数为 $\frac c 2$，但如果这样使得一段只有一个 `X`（由 $X \geqslant Y$ 不可能没有 `X`），则减少尽量少的段数使得每段至少有两个 `X`；
- `X` 尽量均分到每一段中；
- 分隔符 `YXY` 的数量为 $b$，`Y` 的数量为 $Y - 2b$；
- 如果减少了段数，会发生分隔符的合并，但是由于 $X \geqslant Y$，正常情况下可以通过调整使得不出现大于两个分割符的合并；
- $Y - 2b < 0$ 时出现不正常情况，这时需要将 $2b - Y + 1$ 个 `YXY` 合并为形如 `YXYXY...XY` 的东西，把它们都移动到最后一个段处理即可；
- 最后检查是否符合题目条件。

这样构造会在一些情况下出现问题：

- 调整段数后段数变为 $0$（例如 $a = b = 1, c = 2$），应输出无解。
- 原本段数为 $0$，即 $c = 0$：
  - $a = b$ 可构造 `XYXY...XY`；
  - $a = 0$ 可构造 `YY...Y`；
  - $b = 0$ 可构造 `XX...X`；
  - 否则 $a \ne b$，输出无解。

检查是否符合条件只需要判构造的串长度是否为 $n = a + b + c$，例如 $a = b = 0, c = 6$ 时上述方法会构造出 `XXXYYXYY`，应改判为无解。

时间复杂度 $O(n)$。

```cpp
#include<iostream>
#include<string>

using namespace std;

int a,b,c;

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cin>>a>>b>>c;
    if(c&1){
        cout<<-1<<endl;
        return 0;
    }
    if(!c){
        if(!a){
            cout<<b<<endl;
            while(b--)
                cout<<'Y';
            cout<<endl;
        }else if(!b){
            cout<<a<<endl;
            while(a--)
                cout<<'X';
            cout<<endl;
        }else if(a!=b){
            cout<<-1<<endl;
        }else{
            cout<<1<<endl;
            while(a--)
                cout<<"XY";
            cout<<endl;
        }
        return 0;
    }
    bool fl=a<b;
    if(fl)
        swap(a,b);
    int X=a-b+c/2,Y=b+c/2;
    int yxy=b,y=Y-2*b;
    int cnt=yxy+y;
    if(X/cnt==1)
        cnt-=(2*cnt-X+1)>>1;
    if(X&&!cnt){
        cout<<-1<<endl;
        return 0;
    }
    string s;
    auto solve=[&y,&yxy,&s](){
        if(y>0){
            s+="Y";
            --y;
        }else if(yxy>0){
            s+="YXY";
            --yxy;
        }
    };
    for(int i=0;i<cnt;++i){
        for(int j=X/cnt+(i<(X%cnt));j;--j)
            s+='X';
        if(i+1==cnt)
            break;
        if(cnt-i<yxy+y){
            solve();
            solve();
        }else
            solve();
    }
    if(y>=0){
        int c=yxy+y;
        if(c>2){
            for(int i=1;i<=c;++i){
                if(i&1){
                    if(y>0){
                        s+="Y";
                        --y;
                    }else{
                        s+="YXY";
                        --yxy;
                    }
                }else{
                    s+="YXY";
                    --yxy;
                }
            }
        }else{
            while(c--)
                solve();
        }
    }else{
        s+="Y";
        while(y<=0){
            s+="XY";
            ++y;
            --yxy;
        }
        while(yxy--)
            s+="YXY";
    }
    if((int)s.size()!=a+b+c){
        cout<<-1<<endl;
        return 0;
    }
    if(fl){
        for(auto &c:s)
            if(c=='X')
                c='Y';
            else
                c='X';
    }
    int ans=0;
    for(int i=0;i<s.size();){
        int j=i;
        while(j<(int)s.size()&&s[i]==s[j])
            ++j;
        ans=max(ans,j-i);
        i=j;
    }
    cout<<ans<<endl;
    cout<<s<<endl;
    return 0;
}
```
