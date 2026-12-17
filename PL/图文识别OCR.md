# OCR

+ [https://github.com/topics/ocr](https://github.com/topics/ocr)
+ [https://github.com/topics/ocr-recognition](https://github.com/topics/ocr-recognition)
+ [https://github.com/topics/scene-text-recognition](https://github.com/topics/scene-text-recognition)
+ [https://github.com/topics/scene-text-detection](https://github.com/topics/scene-text-detection)
+ [https://github.com/search?q=ocr](https://github.com/search?q=ocr)
+ 评估基准 [https://github.com/opendatalab/OmniDocBench](https://github.com/opendatalab/OmniDocBench)
+ 学习 [https://sourceforge.net/projects/javaocr](https://sourceforge.net/projects/javaocr)


- `ImportError: libGL.so.1: cannot open shared object file: No such file or directory`
    - `apt install libgl1-mesa-glx` debian
    - `yum install mesa-libGL-devel` centos
- ` Could not find library geos_c or load any of its variants ['libgeos_c.so.1', 'libgeos_c.so']`
    - `apt install libgeos-dev` debian
    - `yum install geos-devel` centos

* [https://github.com/PearOCR](https://github.com/PearOCR)
    * [https://pearocr.com](https://pearocr.com)
* [https://github.com/alisen39/TrWebOCR](https://github.com/alisen39/TrWebOCR)
    ```bash
    # python3 -m venv .venv
    # source .venv/bin/activate
    wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
    bash Miniconda3-latest-Linux-x86_64.sh
    eval "$(/root/miniconda3/bin/conda shell.bash hook)"
    conda init
    conda create -n ocr python=3.7 -y
    conda activate ocr
    conda install --yes --file requirements.txt
    conda deactivate # 退出当前环境
    # deactivate
    ```
* 百度飞桨 [https://github.com/PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR)
    * [https://github.com/PaddlePaddle/paddle2onnx](https://github.com/PaddlePaddle/paddle2onnx)
    * [https://www.paddleocr.ai/main/version3.x/deployment/cpp/OCR.html](https://www.paddleocr.ai/main/version3.x/deployment/cpp/OCR.html)
        * [https://www.paddlepaddle.org.cn/inference/v3.0/guides/install/download_lib.html](https://www.paddlepaddle.org.cn/inference/v3.0/guides/install/download_lib.html)
    * [https://www.paddleocr.ai/latest/version3.x/pipeline_usage/OCR.html](https://www.paddleocr.ai/latest/version3.x/pipeline_usage/OCR.html)
        * [https://github.com/PaddlePaddle/PaddleOCR/blob/main/docs/version3.x/model_list.md](https://github.com/PaddlePaddle/PaddleOCR/blob/main/docs/version3.x/model_list.md)
        * [https://gitee.com/paddlepaddle/PaddleOCR/blob/main/docs/version3.x/model_list.md](https://gitee.com/paddlepaddle/PaddleOCR/blob/main/docs/version3.x/model_list.md)
    * [https://www.modelscope.cn/organization/PaddlePaddle](https://www.modelscope.cn/organization/PaddlePaddle)
    * [https://github.com/RapidAI/RapidOCR](https://github.com/RapidAI/RapidOCR)
        * [https://rapidai.github.io/RapidOCRDocs](https://rapidai.github.io/RapidOCRDocs)
            * [https://www.modelscope.cn/models/RapidAI/RapidOCR](https://www.modelscope.cn/models/RapidAI/RapidOCR)
        * [https://github.com/RapidAI/PaddleOCRModelConvert](https://github.com/RapidAI/PaddleOCRModelConvert)
        * ~~[https://github.com/MyMonsterCat/RapidOcr-Java](https://github.com/MyMonsterCat/RapidOcr-Java)~~
            * ~~[https://gitee.com/lc_monster/rapid-ocr-java](https://gitee.com/lc_monster/rapid-ocr-java)~~
        * [https://github.com/byrizki/rusto-rs](https://github.com/byrizki/rusto-rs)
        * [https://github.com/hzkitty/RapidOCR4j](https://github.com/hzkitty/RapidOCR4j)
    * [https://github.com/kamilkrzywanski/tessernot](https://github.com/kamilkrzywanski/tessernot)
    * [https://github.com/GreatV/oar-ocr](https://github.com/GreatV/oar-ocr)
        * ONNX运行时 [https://github.com/pykeio/ort](https://github.com/pykeio/ort)
    * [https://github.com/zibo-chen/rust-paddle-ocr](https://github.com/zibo-chen/rust-paddle-ocr)
        * [https://github.com/zibo-chen/paddle-ocr-capi](https://github.com/zibo-chen/paddle-ocr-capi)
    * [https://github.com/PaddleOCRCore/PaddleOCRApi](https://github.com/PaddleOCRCore/PaddleOCRApi)
        * [https://github.com/PaddleOCRCore/CoreOCROnnx](https://github.com/PaddleOCRCore/CoreOCROnnx)
        * [https://gitee.com/corallite/PaddleOCRApi](https://gitee.com/corallite/PaddleOCRApi)
    * [https://github.com/aiptimizer/TurboOCR](https://github.com/aiptimizer/TurboOCR)
    * [https://github.com/beyondaguan/WinOCRHtml](https://github.com/beyondaguan/WinOCRHtml)
    * [https://github.com/arcships/light-ocr](https://github.com/arcships/light-ocr)
    * [https://github.com/ningpp/flux](https://github.com/ningpp/flux)
    * [https://github.com/geekwenjie/SmartJavaAI](https://github.com/geekwenjie/SmartJavaAI)
        * [https://gitee.com/dengwenjie/SmartJavaAI](https://gitee.com/dengwenjie/SmartJavaAI)
    * [https://github.com/hiroi-sora/PaddleOCR-json](https://github.com/hiroi-sora/PaddleOCR-json)
        * [https://github.com/jerrylususu/PaddleOCR-json-java-api](https://github.com/jerrylususu/PaddleOCR-json-java-api)
        * [https://github.com/doraemonkeys/paddleocr](https://github.com/doraemonkeys/paddleocr)
        * [https://github.com/suifei/ocr-server](https://github.com/suifei/ocr-server)
        * [https://github.com/OneDongua/PaddleOCR-json](https://github.com/OneDongua/PaddleOCR-json)
        * [https://github.com/Kozmosa/PaddleOCR-json](https://github.com/Kozmosa/PaddleOCR-json)
        * [https://github.com/Augtumn/PaddleOCR-json](https://github.com/Augtumn/PaddleOCR-json)
        * [https://github.com/hiroi-sora/Umi-OCR](https://github.com/hiroi-sora/Umi-OCR)
    * [https://github.com/tokimo-lab/tokimo-perception](https://github.com/tokimo-lab/tokimo-perception)
    * [https://github.com/getcharzp/go-ocr](https://github.com/getcharzp/go-ocr)
    * [https://github.com/TeCHiScy/paddleocr-go](https://github.com/TeCHiScy/paddleocr-go)
    * [https://github.com/WenmuZhou/PytorchOCR](https://github.com/WenmuZhou/PytorchOCR)
    * [https://github.com/IvanRolero/LightOCRX](https://github.com/IvanRolero/LightOCRX)
    * [https://github.com/miaomiaosoft/PandaOCR](https://github.com/miaomiaosoft/PandaOCR)
    * [https://github.com/acechat/PaddleOCR-Build](https://github.com/acechat/PaddleOCR-Build)
    * [https://github.com/xushengfeng/eSearch-OCR](https://github.com/xushengfeng/eSearch-OCR)
* [https://github.com/jiangnanboy/JiaJiaOCR](https://github.com/jiangnanboy/JiaJiaOCR)
* [https://github.com/katanaml/sparrow](https://github.com/katanaml/sparrow)
* [https://github.com/oculix-org/Oculix](https://github.com/oculix-org/Oculix)
* [https://github.com/mymagicpower/AIAS](https://github.com/mymagicpower/AIAS)
    * [https://gitee.com/mymagicpower/AIAS](https://gitee.com/mymagicpower/AIAS)
* [https://github.com/microsoft/unilm](https://github.com/microsoft/unilm)
* [https://github.com/ocropus](https://github.com/ocropus)
* [https://sourceforge.net/projects/jocr](https://sourceforge.net/projects/jocr)
* [https://github.com/cdli-gh/Cuneiform-OCR](https://github.com/cdli-gh/Cuneiform-OCR)
* [https://www.gnu.org/software/ocrad](https://www.gnu.org/software/ocrad)
* [https://github.com/Topdu/OpenOCR](https://github.com/Topdu/OpenOCR)
    * [https://www.gitpp.com/open-embodied/openocr](https://www.gitpp.com/open-embodied/openocr)
* [https://github.com/tesseract-ocr/tesseract](https://github.com/tesseract-ocr/tesseract)
    * [https://github.com/nguyenq/tess4j](https://github.com/nguyenq/tess4j)
        * [https://sourceforge.net/projects/tess4j](https://sourceforge.net/projects/tess4j)
        * [https://github.com/senurah/java-tess4J-ocr](https://github.com/senurah/java-tess4J-ocr)
    * [https://github.com/manisandro/gImageReader](https://github.com/manisandro/gImageReader)
    * [https://github.com/otiai10/gosseract](https://github.com/otiai10/gosseract)
    * [https://github.com/yalue/onnxruntime_go](https://github.com/yalue/onnxruntime_go)
    * [https://github.com/sml2h3/ddddocr](https://github.com/sml2h3/ddddocr)
    * [https://github.com/adaptech-cz/Tesseract4Android](https://github.com/adaptech-cz/Tesseract4Android)
    * [https://github.com/zakirkun/tesseract-ocr-for-go](https://github.com/zakirkun/tesseract-ocr-for-go)
    * [https://github.com/antimatter15/tesseract-rs](https://github.com/antimatter15/tesseract-rs)
    * [https://github.com/eurohlam/grocery-expenses-pipeline](https://github.com/eurohlam/grocery-expenses-pipeline)
* [https://github.com/robertknight/ocrs](https://github.com/robertknight/ocrs)
* [https://github.com/86maid/ddddocr](https://github.com/86maid/ddddocr)
* [https://github.com/jhqxxx/aha](https://github.com/jhqxxx/aha)
* [https://github.com/run-llama/llama_index](https://github.com/run-llama/llama_index)
* [https://github.com/TheJoeFin/Text-Grab](https://github.com/TheJoeFin/Text-Grab)
* [https://github.com/datalab-to/surya](https://github.com/datalab-to/surya)
* [https://github.com/scribeocr/scribeocr](https://github.com/scribeocr/scribeocr)
* [https://github.com/plantree/ocr-pwa](https://github.com/plantree/ocr-pwa)
* [https://github.com/ianzhao05/textshot](https://github.com/ianzhao05/textshot)
* [https://github.com/mittagessen/kraken](https://github.com/mittagessen/kraken)
* [https://github.com/ai-ng/2txt](https://github.com/ai-ng/2txt)
* [https://github.com/Greedysky/TTKOCR](https://github.com/Greedysky/TTKOCR)
* [https://github.com/robbyzhaox/myocr](https://github.com/robbyzhaox/myocr)
* [https://github.com/Calamari-OCR/calamari](https://github.com/Calamari-OCR/calamari)
* [https://github.com/JaidedAI/EasyOCR](https://github.com/JaidedAI/EasyOCR)
* [https://github.com/mindee/doctr](https://github.com/mindee/doctr)
* 多模态嵌入 [https://github.com/Tencent/WeMM-Embedding](https://github.com/Tencent/WeMM-Embedding)
* [https://github.com/SeerRay-Lab/Xiaomi-OCR-0](https://github.com/SeerRay-Lab/Xiaomi-OCR-0)
* [https://github.com/Nutlope/llama-ocr](https://github.com/Nutlope/llama-ocr)
* [https://github.com/OpenGVLab/InternVL](https://github.com/OpenGVLab/InternVL)
* [https://github.com/allenai/olmocr](https://github.com/allenai/olmocr)
* [https://github.com/BIT-DataLab/Edit-Banana](https://github.com/BIT-DataLab/Edit-Banana)
* [https://github.com/getomni-ai/zerox](https://github.com/getomni-ai/zerox)
* [https://github.com/vikParuchuri/marker](https://github.com/vikParuchuri/marker)
* [https://github.com/open-mmlab/mmocr](https://github.com/open-mmlab/mmocr)
* [https://github.com/clovaai/donut](https://github.com/clovaai/donut)
* [https://github.com/chineseocr](https://github.com/chineseocr)
    * [https://github.com/docling-project/docling](https://github.com/docling-project/docling)
        * [https://huggingface.co/ibm-granite/granite-docling-258M](https://huggingface.co/ibm-granite/granite-docling-258M)
    * [https://github.com/breezedeus/CnOCR](https://github.com/breezedeus/CnOCR)
    * [https://github.com/breezedeus/pix2text](https://github.com/breezedeus/pix2text)
* [https://github.com/Unstructured-IO/unstructured](https://github.com/Unstructured-IO/unstructured)
* [https://github.com/xyTom/snippai](https://github.com/xyTom/snippai)
* [https://github.com/ouyanghuiyu/chineseocr_lite](https://github.com/ouyanghuiyu/chineseocr_lite)
    ```bash
    python3 -m venv venv
    source venv/bin/activate
    pip3 install tornado numpy opencv_python onnxruntime Shapely pyclipper Pillow libtorch wheel
    python3 backend/main.py
    ```
* 翻译 [https://github.com/HIllya51/LunaTranslator](https://github.com/HIllya51/LunaTranslator)
* [https://github.com/PantsuDango/Dango-Translator](https://github.com/PantsuDango/Dango-Translator)
* [https://github.com/ZGGSONG/STranslate](https://github.com/ZGGSONG/STranslate)
* [https://github.com/OpenNMT](https://github.com/OpenNMT)
    * [https://github.com/argosopentech/argos-translate](https://github.com/argosopentech/argos-translate)
    * [https://github.com/LibreTranslate/LibreTranslate](https://github.com/LibreTranslate/LibreTranslate)
    * [https://github.com/jianchang512/ott](https://github.com/jianchang512/ott)
* [https://github.com/yuka-friends/Windrecorder](https://github.com/yuka-friends/Windrecorder)
* [https://github.com/fruitbars/transbridge](https://github.com/fruitbars/transbridge)
* [https://github.com/hikanner/jta](https://github.com/hikanner/jta)
* [https://github.com/QuentinFuxa/NoLanguageLeftWaiting](https://github.com/QuentinFuxa/NoLanguageLeftWaiting)
* 说图解画 [https://github.com/ShurshanX/AI-Image-Description](https://github.com/ShurshanX/AI-Image-Description)
* 医学识别 [https://github.com/dcm4che/dcm4che](https://github.com/dcm4che/dcm4che)


- 扫描PDF [https://github.com/baicunko/scanyourpdf](https://github.com/baicunko/scanyourpdf)
- [https://github.com/oomol-lab/pdf-craft](https://github.com/oomol-lab/pdf-craft)
- PDF翻译 [https://github.com/Byaidu/PDFMathTranslate](https://github.com/Byaidu/PDFMathTranslate)
- [https://github.com/Feather-2/paper-burner-x](https://github.com/Feather-2/paper-burner-x)
- [https://github.com/xunbu/docutranslate](https://github.com/xunbu/docutranslate)
- PDF转文本 [https://github.com/datalab-to/marker](https://github.com/datalab-to/marker)
- [https://github.com/jorben/markpdfdown](https://github.com/jorben/markpdfdown)
- [https://github.com/ApurveKaranwal/pyOCR](https://github.com/ApurveKaranwal/pyOCR)
- [https://github.com/facebookresearch/nougat](https://github.com/facebookresearch/nougat)
- [https://github.com/ocrmypdf/OCRmyPDF](https://github.com/ocrmypdf/OCRmyPDF)
- [https://github.com/Filimoa/open-parse](https://github.com/Filimoa/open-parse)
- [https://github.com/opendataloader-project](https://github.com/opendataloader-project)
- [https://github.com/run-llama/liteparse](https://github.com/run-llama/liteparse)
- [https://github.com/firecrawl/anydoc](https://github.com/firecrawl/anydoc)
- [https://github.com/raphaelmansuy/edgeparse](https://github.com/raphaelmansuy/edgeparse)
- [https://github.com/tansen87/DocCraft](https://github.com/tansen87/DocCraft)
- Spire.OCR [https://github.com/eiceblue](https://github.com/eiceblue)
- LOGO [https://github.com/msn199959/Logo-2k-plus-Dataset](https://github.com/msn199959/Logo-2k-plus-Dataset)
- [https://github.com/Wangjing1551/LogoDet-3K-Dataset](https://github.com/Wangjing1551/LogoDet-3K-Dataset)
- [https://github.com/qianyiyang1/yolo8-logo-detection](https://github.com/qianyiyang1/yolo8-logo-detection)
- OCR识别 [https://github.com/naptha/tesseract.js](https://github.com/naptha/tesseract.js)
- OCR工具 [https://github.com/hiroi-sora/umi-ocr](https://github.com/hiroi-sora/umi-ocr)
- 中文OCR [https://github.com/breezedeus/cnocr](https://github.com/breezedeus/cnocr)
- OCR工具 [https://github.com/alejandroakbal/image-to-text-ocr](https://github.com/alejandroakbal/image-to-text-ocr)
- 版面分析 [https://layout-parser.github.io](https://layout-parser.github.io)
- 版面解析 [https://layout-parser.readthedocs.io/en/latest/example/deep_layout_parsing/index.html](https://layout-parser.readthedocs.io/en/latest/example/deep_layout_parsing/index.html)
- 文字识别 [https://github.com/rapidocr/rapidocr](https://github.com/rapidocr/rapidocr)
- OCR识别 [https://tesseract.projectnaptha.com](https://tesseract.projectnaptha.com)
- 视觉识别 [https://github.com/javpower/javavision](https://github.com/javpower/javavision)
- OCR模型 [https://github.com/Tencent-Hunyuan/HunyuanOCR](https://github.com/Tencent-Hunyuan/HunyuanOCR)
- 字幕提取 [https://github.com/yaofanguk/video-subtitle-extractor](https://github.com/yaofanguk/video-subtitle-extractor)
- OCR增强 [https://github.com/dicklesworthstone/llm_aided_ocr](https://github.com/dicklesworthstone/llm_aided_ocr)
- OCR模型 [https://github.com/ucas-haoranwei/got-ocr2.0](https://github.com/ucas-haoranwei/got-ocr2.0)
- 屏幕翻译 [https://github.com/danily07/translumo](https://github.com/danily07/translumo)
- OCR识别 [https://github.com/ihatecs/deepseek-ocr-client](https://github.com/ihatecs/deepseek-ocr-client)
- PDF识别 [https://github.com/rapidal/rapidocrpdf](https://github.com/rapidal/rapidocrpdf)



**Windows 原生 OCR 引擎（Windows.Media.Ocr.OcrEngine WinRT API）/ OneOCR**

> 截图和相册中的提取文本功能的引擎，下载`msixbundle`，然后将其重命名为.zip（或7z直接打开）并提取：`oneocr.dll`、`oneocr.onemodel`、`onnxruntime.dll`，截图多`opencv_world480.dll`和其他`opencv_*.dll`文件

+ [https://learn.microsoft.com/zh-cn/uwp/api/windows.media.ocr](https://learn.microsoft.com/zh-cn/uwp/api/windows.media.ocr)
    + Windows 照片查看器/相册 `https://apps.microsoft.com/detail/9wzdncrfjbh4`
    + 截图和草图 `https://apps.microsoft.com/detail/9mz95kl8mr0l`
+ [https://github.com/search?q=winocr](https://github.com/search?q=winocr)


* [https://github.com/b1tg/win11-oneocr](https://github.com/b1tg/win11-oneocr)
    * ~~[https://github.com/EtienneLamoureux/oneocr-wrapper](https://github.com/EtienneLamoureux/oneocr-wrapper)~~
    * [https://github.com/hawkhai/win11-oneocr](https://github.com/hawkhai/win11-oneocr)
    * [https://github.com/Tzwcard/Win11-OneOCR](https://github.com/Tzwcard/Win11-OneOCR)
    * [https://github.com/deltqz/oneocr-cli](https://github.com/deltqz/oneocr-cli)
    * [https://github.com/wangfu91/oneocr-rs](https://github.com/wangfu91/oneocr-rs)
    * [https://github.com/xulihang/oneocr4j](https://github.com/xulihang/oneocr4j) dll
    * [https://github.com/oneocr/api](https://github.com/oneocr/api) FFM(Java Foreign Function & Memory API)
* [https://github.com/Coxxs/sp-oneocr](https://github.com/Coxxs/sp-oneocr) dll
* [https://github.com/BonzY1337/WINOCR](https://github.com/BonzY1337/WINOCR)
* [https://github.com/riddleling/winocr](https://github.com/riddleling/winocr)
* [https://github.com/WSIKUN5/dsh-plugin-mumu/blob/main/lib/mumu-ocr.ps1](https://github.com/WSIKUN5/dsh-plugin-mumu/blob/main/lib/mumu-ocr.ps1)
* [https://github.com/Aliothmoon/SnipGlyph](https://github.com/Aliothmoon/SnipGlyph)
* [https://github.com/rstms/winocr](https://github.com/rstms/winocr)
* [https://github.com/ifeng0188/go-winocr](https://github.com/ifeng0188/go-winocr)
* [https://github.com/AuroraWright/oneocr](https://github.com/AuroraWright/oneocr) 下载`oneocr.dll`
    * [https://github.com/pasitgut/one-ocr](https://github.com/pasitgut/one-ocr)
* [https://github.com/delolimancer/Point-Translate](https://github.com/delolimancer/Point-Translate)
* [https://github.com/zh-h/windows.media.ocr.cli](https://github.com/zh-h/windows.media.ocr.cli)
* [https://github.com/GitHub30/winocr](https://github.com/GitHub30/winocr)
* [https://github.com/Kevohiggins/WinOCRScanner](https://github.com/Kevohiggins/WinOCRScanner)
* [https://github.com/recursive-ai-oss/oneocr-csharp](https://github.com/recursive-ai-oss/oneocr-csharp)
* [https://github.com/BinaryBear0x/WinOCR](https://github.com/BinaryBear0x/WinOCR)
* [https://github.com/Viderl/winocr](https://github.com/Viderl/winocr)


**微信WeChatOCR**

+ [https://github.com/search?q=WeChatOCR](https://github.com/search?q=WeChatOCR)
+ [https://github.com/search?q=wxocr](https://github.com/search?q=wxocr)

* [https://github.com/EEEEhex/QQImpl](https://github.com/EEEEhex/QQImpl)
    * [https://github.com/swigger/wechat-ocr](https://github.com/swigger/wechat-ocr)
        * [https://github.com/yiGmMk/wxocr](https://github.com/yiGmMk/wxocr)
* [https://github.com/MaaXYZ/WeChatOCR-SDK](https://github.com/MaaXYZ/WeChatOCR-SDK)
* [https://github.com/ZGGSONG/WeChatOcr](https://github.com/ZGGSONG/WeChatOcr)
* [https://github.com/fanchenggang/wechat-ocr-go](https://github.com/fanchenggang/wechat-ocr-go)
* [https://github.com/blueveryday/WeChatOCR](https://github.com/blueveryday/WeChatOCR)
* [https://github.com/eielyving/OCRCO](https://github.com/eielyving/OCRCO)
* [https://github.com/Knighthood2001/wechat_OCR](https://github.com/Knighthood2001/wechat_OCR)
* [https://github.com/runi898/WeChatOcr](https://github.com/runi898/WeChatOcr)
* [https://github.com/liu-delong/wechat_ocr](https://github.com/liu-delong/wechat_ocr)


**目标检测（Object Detection）**

* YOLO [https://github.com/Megvii-BaseDetection/YOLOX](https://github.com/Megvii-BaseDetection/YOLOX)
* [https://github.com/ultralytics/ultralytics](https://github.com/ultralytics/ultralytics)
* [https://github.com/meituan/YOLOv6](https://github.com/meituan/YOLOv6)
* [https://github.com/WongKinYiu/yolov7](https://github.com/WongKinYiu/yolov7)
* [https://github.com/WongKinYiu/yolov9](https://github.com/WongKinYiu/yolov9)
* [https://github.com/THU-MIG/yolov10](https://github.com/THU-MIG/yolov10)
* [https://github.com/sunsmarterjie/yolov12](https://github.com/sunsmarterjie/yolov12)
* [https://github.com/iMoonLab/yolov13](https://github.com/iMoonLab/yolov13)
* Psenet [https://github.com/WenmuZhou/PSENet.pytorch](https://github.com/WenmuZhou/PSENet.pytorch)
* [https://github.com/pfnet/pfrl](https://github.com/pfnet/pfrl)
* 结构化描述 [https://github.com/SeanWong17/album-assetizer](https://github.com/SeanWong17/album-assetizer)
* 图像分割 [https://github.com/syscv/sam-hq](https://github.com/syscv/sam-hq)
* SLAM追踪 [https://github.com/pkzhou/pointslot](https://github.com/pkzhou/pointslot)
* 图像分割 [https://github.com/facebookresearch/segment-anything](https://github.com/facebookresearch/segment-anything)
* 人脸检测 [https://github.com/nenadmarkus/picojs](https://github.com/nenadmarkus/picojs)
* 人脸遮挡 [https://github.com/ORB-HD/deface](https://github.com/ORB-HD/deface)
* 视频分析 [https://github.com/sherlockchou86/VideoPipe](https://github.com/sherlockchou86/VideoPipe)
* 步态识别 [https://github.com/shiqiyu/opengait](https://github.com/shiqiyu/opengait)
* 目标检测 [https://matt-rickard.com/runescape-machine-learning](https://matt-rickard.com/runescape-machine-learning)
* 实时检测 [https://github.com/ngxson/smolvlm-realtime-webcam](https://github.com/ngxson/smolvlm-realtime-webcam)
* 动作捕捉 [https://github.com/amyangxyz/mikapo](https://github.com/amyangxyz/mikapo)
* 人脸检测 [https://github.com/rupertbenwiser/libfacedetection](https://github.com/rupertbenwiser/libfacedetection)


**图像分类（Classification）**

+ [https://github.com/topics/image-classification](https://github.com/topics/image-classification)

* [https://github.com/PaddlePaddle/PaddleClas](https://github.com/PaddlePaddle/PaddleClas)
* [https://github.com/vvduc1803/Yolov8_cls](https://github.com/vvduc1803/Yolov8_cls)
* [https://github.com/jacobgil/pytorch-grad-cam](https://github.com/jacobgil/pytorch-grad-cam)
* RT-DETR
* ConvNeXt
* EfficientNetV2
* Swin Transformer
* Vision Transformer (ViT)
* ResNet50
* ArcFace
* Faiss
* Faster R-CNN
* RetinaNet
* Grounding DINO
* CLIP/DINOv2
* Detectron2
* MMDetection
* DeepLogo2
* PP-LCNet
* TripletLoss
* Logodetect
* [https://github.com/AndsGo/reverse_image_search](https://github.com/AndsGo/reverse_image_search)
* [https://github.com/luosimi/Local_Similar_Image_Search_kll](https://github.com/luosimi/Local_Similar_Image_Search_kll)
* 土地覆盖分类 [https://github.com/bao18/open_earth_map](https://github.com/bao18/open_earth_map)
* 图像增强 [https://github.com/albumentations-team/albumentations](https://github.com/albumentations-team/albumentations)
* 人脸修复 [https://github.com/sczhou/codeformer](https://github.com/sczhou/codeformer)
* 图像替换 [https://github.com/aigcdesigngroup/replaceanything](https://github.com/aigcdesigngroup/replaceanything)
* 照片上色 [https://deepai.org/machine-learning-model/colorizer](https://deepai.org/machine-learning-model/colorizer)
* 图像分类 [https://github.com/bumble-tech/private-detector](https://github.com/bumble-tech/private-detector)
* 去除水印 [https://github.com/zuruoke/watermark-removal](https://github.com/zuruoke/watermark-removal)
* 图像分割 [https://github.com/paddlepaddle/paddleseg/tree/release/2.5/matting](https://github.com/paddlepaddle/paddleseg/tree/release/2.5/matting)
* 图像增强 [https://github.com/djdefrag/qualityscaler](https://github.com/djdefrag/qualityscaler)
* 图像相似 [https://segmentfault.com/a/1190000038308093](https://segmentfault.com/a/1190000038308093)
* AI去物体 [https://objectremover.com](https://objectremover.com)
* 图像分割 [https://github.com/casia-iva-lab/fastsam](https://github.com/casia-iva-lab/fastsam)
* 证件照生成 [https://github.com/zeyi-lin/hivisionidphotos](https://github.com/zeyi-lin/hivisionidphotos)
* 证件照处理 [https://github.com/aoguai/liying](https://github.com/aoguai/liying)
* 图像生成 [https://github.com/ali-vilab/ace](https://github.com/ali-vilab/ace)
* AI换脸 [https://github.com/idootop/magicmirror](https://github.com/idootop/magicmirror)
* 视频生成 [https://github.com/modelscope/diffsynth-studio](https://github.com/modelscope/diffsynth-studio)
* 虚拟试衣 [https://github.com/yisol/idm-vton](https://github.com/yisol/idm-vton)
* 头像贴纸 [https://github.com/fofr/cog-face-to-sticker](https://github.com/fofr/cog-face-to-sticker)
* 图像生成 [https://github.com/hvision-nku/storydiffusion](https://github.com/hvision-nku/storydiffusion)
* 图片修复 [https://github.com/lxfater/inpaint-web/tree/main](https://github.com/lxfater/inpaint-web/tree/main)
* 语音生图 [https://github.com/zeke/livestory](https://github.com/zeke/livestory)
* 视频生成 [https://github.com/pku-yuangroup/open-sora-plan](https://github.com/pku-yuangroup/open-sora-plan)
* 图像控制 [https://github.com/mikubill/sd-webui-controlnet](https://github.com/mikubill/sd-webui-controlnet)
* 视频生成 [https://github.com/aifsh/comfyui-mimicmotion](https://github.com/aifsh/comfyui-mimicmotion)
* 视频翻译 [https://github.com/sutro-planet/easyvideotrans-service](https://github.com/sutro-planet/easyvideotrans-service)
* 遥感GIS分析 [https://github.com/ruiduobao](https://github.com/ruiduobao)
* 背景抠除 [https://github.com/janily/background-erase](https://github.com/janily/background-erase)


**特征匹配（Feature Matching）**

* [https://github.com/huggingface/pytorch-image-models](https://github.com/huggingface/pytorch-image-models)
* [https://github.com/facebookresearch/dinov2](https://github.com/facebookresearch/dinov2)


**图像向量化检索 (Image Embedding)余弦相似度（Cosine Similarity）**
* 向量检索 [https://github.com/cohere-ai/diskvectorindex](https://github.com/cohere-ai/diskvectorindex)



**Vision Language Models(VLM)**

* [https://github.com/rednote-hilab/dots.ocr](https://github.com/rednote-hilab/dots.ocr)
* [https://github.com/datalab-to/chandra](https://github.com/datalab-to/chandra)
* [https://github.com/opendatalab/MinerU](https://github.com/opendatalab/MinerU)
* [https://github.com/Ucas-HaoranWei/GOT-OCR2.0](https://github.com/Ucas-HaoranWei/GOT-OCR2.0)
* [https://github.com/EvolvingLMMs-Lab/lmms-eval](https://github.com/EvolvingLMMs-Lab/lmms-eval)
* 视频大模型 [https://llama-vid.github.io](https://llama-vid.github.io)
