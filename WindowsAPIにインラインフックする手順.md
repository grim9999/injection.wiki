## VisualStudioでDLLのデバッグ



## ml.exeでのアセンブラ作成、DLLへのリンク（フック先のコードを記述する際にアセンブリで書く）
1. Dllmain.cppファイルと同ディレクトリに、アセンブラを記述するファイル（XXXX.asm）を作成する
1. XXXX.asmにアセンブリを記述する
* optionのPROLOGUE:NONE, EPILOGUE:NONEは、関数エピローグ、プロローグコードを自動で入れられないようにするために記述する
* .codeとendの間にコードを記述する<br>
![image](https://user-images.githubusercontent.com/110430286/221106276-2a35a8f6-abb3-475c-b34c-1dd5fa02c7f0.png)
1. cl.exeでXXXX.asmをアセンブルする
* cl.exeは以下にある
> C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Tools\MSVC\14.32.31326\bin\Hostx86\x86
* アセンブルコマンドは以下
* /c はリンクしないという意味。 /Foは出力先、/Ziはシンボリックでバック情報を追加するという意味
> >ml /c /Fo "C:\Users\UserName\source\repos\shellcode1\Dll_sample\hook.obj" /Zi "C:\Users\UserName\source\repos\shellcode1\Dll_sample\hook.asm"
1. DLLコードからアセンブラコードを呼び出す
* DLL内にアセンブラで定義した関数呼び出しを記述する
> extern "C" unsigned int __stdcall TestProc(unsigned int dwValue);
* 以下で関数を呼び出す
> unsigned int dwReturn = TestProc(dwValue);
1. アセンブラのオブジェクトファイルをリンクする
> DLLプロジェクトのプロパティから 構成プロパティ>リンカー>入力>追加の依存ファイル にオブジェクトファイル(hook.obj)のパスを追加する
1. この状態でデバッグ実行するとDLLとアセンブラを一緒にデバッグできる