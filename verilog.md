### verilog維基百科:[verilog](https://zh.wikipedia.org/zh-tw/Verilog)
#### verilog 語法測試

moudule hello;
initial

begin
$display("hello");
#50 $finish;
end

emoudule

```
moudule hello;
initial

begin
$display("hello");
#50 $finish;
end

emoudule
```

#### iverilog指令

iverilog -o 輸出檔案名稱 輸入檔案名稱.v

vvp 輸出檔案名稱

```
iverilog -o hello hello.v
vvp hello
<br>
hello
```
