
Holds the widget configuration, such as fonts, background color of the ui elements and dynamic text for UI elements

**`URL`** : `{account}.nanorep.co/widget/scripts/cnf.json`

**`Query Parameters`** : 
```
kb={knowledgeBase}
isFloat=true
context={contextName:contextValue,contextName:contextValue..}
```

**`Method`** : `GET`

**`Session required`** : None

**`Sample URL`**: https://nanorep.nanorep.co/widget/scripts/cnf.json?Referer=app/com.nanorep.NanoDemoApp/iOS/14/app&kb=English&isFloat=true

## Success Responses

**`Code`** : `200 OK`

**`Content`** : In this example, the user can see the configuration in json format:

```json
{
    "serverUrl": "eu1-1.nanorep.com",
    "id": "2959846",
    "domainURL": "English",
    "cacheVar": "636503163658708988",
    "accountUrl": "nanorep.nanorep.co",
    "limited": false,
    "translationLanguages": "de,en,es,fr,iw,pt",
    "chatEnabled": true,
    "goResponseBranding": false,
    "integrateWithGA": true,
    "autocompleteEnabled": true,
    "autocomplete_maxQueryLength": 5,
    "hasGuides": true,
    "guides": [
        {
            "id": "878512442",
            "name": "Passwordtest",
            "journeyTrackingEnabled": false,
            "associatedConversionId": "0",
            "playerProperties": {
                "animatedAs": "bump",
                "triggerAt": {
                    "search": true
                },
                "highlightSteps": "blur",
                "fontFamily": "Open Sans",
                "permissions": {
                    "back": true,
                    "close": true,
                    "feedback": true
                },
                "taskCompletion": false,
                "buttonId": "guide_1470314411851",
                "urls": [
                    "http://store.nanorep.com/customer/account/forgotpassword/",
                    "http://www.portoseguro.com.br/"
                ]
            }
        },
        {
            "id": "891792352",
            "name": "exe API call",
            "journeyTrackingEnabled": false,
            "associatedConversionId": "0",
            "playerProperties": {
                "animatedAs": "bump",
                "triggerAt": {
                    "search": true
                },
                "highlightSteps": "blur",
                "fontFamily": "Open Sans",
                "permissions": {
                    "back": true,
                    "close": true,
                    "feedback": true
                },
                "taskCompletion": false,
                "buttonId": "guide_1473754050145",
                "urls": [
                    "https://cloudconvert.com/api/convert/pdf-to-html"
                ]
            }
        },
        {
            "id": "895869312",
            "name": "tracking order",
            "journeyTrackingEnabled": false,
            "associatedConversionId": "0",
            "playerProperties": {
                "animatedAs": "bump",
                "triggerAt": {
                    "search": true
                },
                "highlightSteps": "blur",
                "fontFamily": "Open Sans",
                "permissions": {
                    "back": true,
                    "close": true,
                    "feedback": true
                },
                "taskCompletion": false,
                "buttonId": "guide_1474809064158",
                "urls": [
                    "http://www.bestbuy.com/?intl=nosplash"
                ]
            }
        },
        {
            "id": "915480722",
            "name": "language",
            "journeyTrackingEnabled": false,
            "associatedConversionId": "0",
            "playerProperties": {
                "animatedAs": "bump",
                "triggerAt": {
                    "search": true
                },
                "highlightSteps": "blur",
                "fontFamily": "Open Sans",
                "permissions": {
                    "back": true,
                    "close": true,
                    "feedback": true
                },
                "taskCompletion": false,
                "buttonId": "guide_1479734738719",
                "urls": [
                    "http://www.portoseguro.com.br/"
                ]
            }
        },
        {
            "id": "916997902",
            "name": "Test",
            "journeyTrackingEnabled": false,
            "associatedConversionId": "0",
            "playerProperties": {
                "animatedAs": "bump",
                "triggerAt": {
                    "search": false,
                    "button": true
                },
                "highlightSteps": "blur",
                "fontFamily": "Open Sans",
                "permissions": {
                    "close": true,
                    "back": true,
                    "feedback": true
                },
                "taskCompletion": false,
                "buttonId": "guide_1480326751677",
                "urls": [
                    "http://widget.dandush.org/"
                ]
            }
        },
        {
            "id": "932036862",
            "name": "test1",
            "journeyTrackingEnabled": false,
            "associatedConversionId": "0",
            "playerProperties": {
                "animatedAs": "bump",
                "triggerAt": {
                    "search": true
                },
                "highlightSteps": "blur",
                "fontFamily": "Open Sans",
                "permissions": {
                    "back": true,
                    "close": true,
                    "feedback": true
                },
                "taskCompletion": false,
                "buttonId": "guide_1482328956748",
                "urls": [
                    "http://widget.dandush.org/"
                ]
            }
        },
        {
            "id": "997528302",
            "name": "Voucher",
            "journeyTrackingEnabled": false,
            "associatedConversionId": "0",
            "playerProperties": {
                "animatedAs": "bump",
                "triggerAt": {
                    "search": true,
                    "button": false
                },
                "highlightSteps": "blur",
                "fontFamily": "Open Sans",
                "permissions": {
                    "close": true,
                    "back": true,
                    "feedback": true
                },
                "taskCompletion": false,
                "buttonId": "guide_1494454997828",
                "urls": [
                    "http://www.cooksongold.com/product_detail.jsp?add=Y",
                    "https://www.cooksongold.com/your_basket.jsp"
                ]
            }
        },
        {
            "id": "1014545482",
            "name": "Submenu test",
            "journeyTrackingEnabled": false,
            "associatedConversionId": "0",
            "playerProperties": {
                "animatedAs": "bump",
                "triggerAt": {
                    "search": true
                },
                "highlightSteps": "blur",
                "fontFamily": "Open Sans",
                "permissions": {
                    "back": true,
                    "close": true,
                    "feedback": true
                },
                "taskCompletion": false,
                "buttonId": "guide_1497500654894",
                "urls": []
            }
        },
        {
            "id": "1086340612",
            "name": "View Orders",
            "journeyTrackingEnabled": false,
            "associatedConversionId": "0",
            "playerProperties": {
                "animatedAs": "bump",
                "triggerAt": {
                    "search": true
                },
                "highlightSteps": "blur",
                "fontFamily": "Open Sans",
                "permissions": {
                    "back": true,
                    "close": true,
                    "feedback": true
                },
                "taskCompletion": false,
                "buttonId": "guide_1511433266413",
                "urls": [
                    "http://store.nanorep.com/customer/account/login/",
                    "http://store.nanorep.com/customer/account/index/"
                ]
            }
        },
        {
            "id": "1086346582",
            "name": "account management",
            "journeyTrackingEnabled": false,
            "associatedConversionId": "0",
            "playerProperties": {
                "animatedAs": "bump",
                "triggerAt": {
                    "search": true
                },
                "highlightSteps": "blur",
                "fontFamily": "Open Sans",
                "permissions": {
                    "back": true,
                    "close": true,
                    "feedback": true
                },
                "taskCompletion": false,
                "buttonId": "guide_1511435081582",
                "urls": [
                    "https://www.bestbuy.com/",
                    "https://www.bestbuy.com/site/electronics/gift-cards/cat09000.c?id=cat09000#/"
                ]
            }
        }
    ],
    "kbId": "633763325358580000",
    "kbName": "English",
    "kbLanguageCode": "en",
    "supportCenterDomain": "support.nanorep.com",
    "mainSiteURL": "http://nanorep.com/support",
    "customEscalationLink": "",
    "customEscalationLink_target": 1,
    "mobileWidgetEnabled": true,
    "useCustomEncoding": false,
    "customEncoding": "windows-1255",
    "supportBlockQuotes": false,
    "translationEnabled": true,
    "translationApiKey": "Microsoft:'9F604984C15229D2ED188B3B0F900D5F87581FB1',GoogleV1:'AIzaSyB4Ecx3LpOKRXB8aYeuoWTLGI_EVLZ98uw',GoogleV2:'AIzaSyAnmoAfTUZU2Hbc3RttwYaBdsD5-GoA98E'",
    "chatConfiguration": "{\"active\":\"LP\",\"LP\":{\"id\":\"62748141\",\"server\":null,\"apiKey\":null},\"nR\":{},\"skill\":\"\",\"maxAvailabilityTime\":\"0\",\"preChat\":true,\"postChat\":false,\"preChatEncoding\":null,\"showEmailButton\":false,\"popup\":{\"enabled\":true,\"size\":[null,null]},\"hideSendToEmail\":false,\"heightInDynamicEmbed\":0,\"dynamicSize\":\"\",\"initialStatus\":\"Please wait for an agent to answer...\"}",
    "showChatConfiguration": 0,
    "customEscalationLink_Action": 1,
    "chatCallingStatus": "",
    "skinName": "Modern",
    "widgetVersion": "v2",
    "floatSideMargin": 10,
    "floatBottomMargin": 10,
    "floatWidgetContainerPadding": "0",
    "floatTeaser_MinifiedSize": [
        290,
        35
    ],
    "floatTeaser_ContainerSize": [
        290,
        70
    ],
    "floatTeaser_WidgetSize": [
        290,
        70
    ],
    "floatTeaser_WidgetPosition": [
        0,
        0
    ],
    "floatCollapsed_ContainerSize": [
        400,
        70
    ],
    "floatCollapsed_WidgetSize": [
        400,
        70
    ],
    "floatCollapsed_WidgetPosition": [
        0,
        0
    ],
    "floatExpanded_ContainerSize": [
        400,
        580
    ],
    "floatExpanded_WidgetSize": [
        400,
        580
    ],
    "floatExpanded_WidgetPosition": [
        0,
        0
    ],
    "floatChat_ContainerSize": [
        460,
        580
    ],
    "floatChat_WidgetSize": [
        460,
        580
    ],
    "floatChat_WidgetPosition": [
        0,
        0
    ],
    "floatTeaserImage": "",
    "floatCollapsedImage": "",
    "floatExpandedImage": "",
    "floatChatImage": "",
    "floatContainerBoxShadow": 10,
    "floatOpenOnHover": true,
    "floatTeaserShowsWidget": true,
    "floatTeaser_text": "",
    "floatTeaser_textColor": "Black",
    "floatTeaser_textFont": "font-family:Arial;font-size:14px;font-weight:bold;text-decoration:none;font-style:normal",
    "floatTeaser_textPosition": [
        17,
        6
    ],
    "floatTeaser_textSize": [
        85,
        30
    ],
    "floatEnlarged_ContainerSize": [
        650,
        660
    ],
    "floatEnlarged_WidgetSize": [
        650,
        660
    ],
    "floatLoadSize": [
        290,
        0
    ],
    "titleNormalText": "Get Instant Answers:",
    "titleTeaserText": "Customer Service",
    "customChatButtonText": "",
    "customEmailButtonText": " ",
    "hideByEmailIcon": false,
    "customNoAnswersText": "Sorry, could you please rephrase that?",
    "customNoAnswersTextContext": "Sorry, we could not find any relevant results, would you like to rephrase your query?",
    "readOnlyModeAlert": "",
    "topicPostConfirmationText": "",
    "showSupportCenterArticleOpenerLink": false,
    "sharingSupportCenterLinkProtocol": "",
    "promotionalArticleId": 0,
    "promotionalArticlePosition": "",
    "dockRTL": false,
    "answerFooter": "",
    "showFooterOnlyOnLastAnswer": false,
    "initialText": "Type your question here",
    "feedbackDialogType": 1,
    "floatOpenOnLoad": false,
    "floatAutoMinimizeTimeout": 0,
    "autoQuestions": "",
    "autoQuestionsInterval": "5000",
    "autoQuestionsTypeEffect": true,
    "repeatAutoQuestions": true,
    "floatMarginBottom": 10,
    "customerBrandingLogo": "",
    "showLogoInCollapsedMode": true,
    "showFooterWithContactForm": true,
    "floatBackImagePosition": "top:-130px;right:6px;z-index:10",
    "floatBackImageAsk": "634030922505080225",
    "titleBGColor": "#0D4FF7",
    "onLoadPageScript": "  (function() { \tvar sc = document.createElement(\"script\");  \tsc.src = '//www.nanorep.com/customers/nanoRep/mobile_start_circle.js';  \tdocument.head.appendChild(sc); })(); ",
    "customScript": "",
    "persistentChannelingBar": false,
    "enableSearchInBody": false,
    "showSearchButton": false,
    "customCSS": "\t div#widgetTitleWrapper, .widgetBGcolor{\t background-color: #0D4FF7;}\t.widgetBGColorAsText{\t color: #0D4FF7;}\t div#widgetFooterWrapper {\t background-color: #0D4FF7;}\t div#widgetMinimizedFooter {\t background-color: #0D4FF7;}tbody tr td div table tbody tr td div div p img {width: 100% !important;} #widgetContainer{-moz-border-radius: 0px; -webkit-border-radius: 0px;   border-radius: 0px; } ",
    "customization": {
        "titleFont": "",
        "answerTitleColor": "0aa0ff",
        "answerTitleFont": "",
        "answerBodyColor": "#4a4a4a",
        "answerBodyFont": "",
        "widgetBackgroundColor": "#eaeaea"
    },
    "voiceEnabled": true,
    "mobileResponsive": true,
    "languageDictionary": "initializeNS(\"ISQ.Widget.Texts\");ISQ.Widget.Texts.en={filesDeleted:\"Due to a connection error, your files has been deleted. please upload the files again\",fileBlockedFileSize:\"Attachment failed. Max file size is %var% MB.\",fileExtensionBlocked:\"File extension %var% is not permitted\",fileMaxReached:\"You cannot add anymore files\",fileBlocked:\"You can't add attachments at this time, please try again later\",chooseFile:\"Choose file...\",dir:\"ltr\",textAlign:\"left\",negativeTextAlign:\"right\",titleTeaserText:\"Get Instant Answers:\",titleNormalText:\"Get Instant Answers:\",loginError:\"Oops... something went wrong. Please try again later\",askNowLink:\"Ask an Agent\",chatNow:\"Chat with an Agent\",askBy:\"Ask an Agent by:\",email:\"Email\",chat:\"Chat\",newSearch:\"New Search\",xmlObjectError:\"Error parsing xml. unable to continue.\",searchMsgResults:\" or \",searchMsgNOResults:\"No results for '{QUERY}'. Try a different phrasing or ask an agent.\",searchMsgNOResultsContext:\"No answer found for '{CONTEXT}'. Contact us today and let us know\",wrongLogin:\"Oops... something went wrong. Please try again\",closeChat:\"End chat\",sendBtn:\"Send\",like:\"Like!\",dislike:\"Dislike\",chatCallingStatus:\"Please wait for an agent to answer...\",chatTyping:\" is typing...\",chattingNow:\"Chatting with \",chatJoined:\" has joined the chat.\",chatClosed:\"Chat closed\",chatConnectionError:\"Oh, snap! Looks like we lost connection to the server. Try refreshing the page in a few minutes.\",resumeChat:\"Chat resumed\",quickAnswer:\"Suggested answer:\",sendChat:\"Send\",confirmEndChat:\"This will end your chat session. Are you sure?\",me:\"Me\",emailChat:\"Email this chat transcript\",emailChatSent:\"Your chat transcript will be sent to your email address at the end of your chat\",enterEmail:\"Enter Email\",emailValidation:\"Please enter a valid email address\",cancel:\"Cancel\",back:\"&lt; Back\",translating:\"Translating\",next:\"Next &gt;\",prev:\"&lt; Prev\",readOnlyModeAlert:\"Temporarily unavailable\",topicPostConfirmationText:\"Thank you for submitting your question, you will receive an email reply shortly.<br/><br/>In the meantime, feel free to ask any further questions you may have in the box above.\",useThisAnswer:\"Use This Answer\"};",
    "skinCustomRTLCSSfile": "/widget/skins/floatSquare/rtl_modern.css",
    "skinCSS": "@import url(//fonts.googleapis.com/css?family=Roboto:300,400,500,700);#fontPreloader{position:absolute;font-size:10px;top:-9999px}\n#fontPreloader #fw100{font-weight:100}#fontPreloader #fw300{font-weight:300}\n#fontPreloader #fw400{font-weight:400}#fontPreloader #fw500{font-weight:500}\n#fontPreloader #fw700{font-weight:700}html.widgetskin_css_file{direction:rtl}\n*{font-family:'Roboto',Arial,sans-serif}body,table,td,input,textarea,div,span,p{font-family:inherit;font-size:14px}\n.contactForm .CF_listDivItem input[type=\"checkbox\"],.contactForm .CF_listRadioDiv .CF_listDivItem input{margin-top:4px}\n.contactForm{background-color:#f9f9f9}#widgetContainer{position:absolute;background-color:#e6e6e6;border:solid 1px #009fd4;border-top-width:1px;border-bottom-width:1px;-moz-border-radius:5px 5px 5px 5px;-webkit-border-radius:5px 5px 5px 5px;border-radius:5px 5px 5px 5px;overflow:hidden;*border:0}\n#widgetContainer.fullScreen{-moz-border-radius:0;-webkit-border-radius:0;border-radius:0}\n#widgetContainer.fullScreen #floatButtonsWrapper{display:none}.fullscreenMobile{background:#e6e6e6}\n.fullscreenMobile .nr-feedback-dialog{padding:15px 0 15px 15px}.fullscreenMobile #faqList{padding-bottom:20px;z-index:2}\n.fullscreenMobile #widgetFooterWrapper{height:0!important;z-index:0!important;bottom:20px!important;overflow:visible!important;position:absolute!important}\n.fullscreenMobile #widgetFooter{background:none!important}.fullscreenMobile #footerNanoRepLink{margin:0 7px}\n.fullscreenMobile .nr-autocomplete.nr-autocomplete-default .nr-autocomplete-buttons{width:43px}\n.widgetBGcolor{background-color:#009fd4}.widgetBGColorAsText{color:#009fd4}\n.widgetTextColor{color:#fff}#widgetTitleWrapper{background-color:#009fd4;line-height:normal;height:50px}\n#widgetTitleText{float:none;color:#fff;width:auto;padding:0;margin:0 18px;text-align:center;font-weight:300;font-size:18px;line-height:50px}\n.nr-widget-state-minified #widgetTitleWrapper,.nr-widget-state-teaser #widgetTitleWrapper{height:35px}\n.nr-widget-state-teaser #widgetTitleText{font-size:18px;font-weight:300;line-height:35px}\n.nr-widget-state-minified #widgetTitleText{display:none}.nr-widget-state-minified #floatButtonsWrapper,.nr-widget-state-teaser #floatButtonsWrapper{padding:0}\n.nr-widget-state-minified #floatButtonsWrapper a,.nr-widget-state-teaser #floatButtonsWrapper a{padding:8px;margin-top:0}\n.nr-widget-state-minified .nr-autocomplete.nr-autocomplete-default .nr-autocomplete-buttons,.nr-widget-state-teaser .nr-autocomplete.nr-autocomplete-default .nr-autocomplete-buttons{line-height:35px}\n.nr-widget-state-minified .nr-autocomplete.nr-autocomplete-default .nr-autocomplete-area,.nr-widget-state-teaser .nr-autocomplete.nr-autocomplete-default .nr-autocomplete-area{height:35px}\n.nr-widget-state-minified .nr-autocomplete.nr-autocomplete-default .nr-autocomplete-input,.nr-widget-state-teaser .nr-autocomplete.nr-autocomplete-default .nr-autocomplete-input{padding:8px 35px 7px 10px;font-size:16px}\n.nr-widget-state-minified .nr-autocomplete-rtl.nr-autocomplete-default .nr-autocomplete-input,.nr-widget-state-teaser .nr-autocomplete-rtl.nr-autocomplete-default .nr-autocomplete-input{padding:8px 10px 8px 35px}\n.nr-widget-state-minified .nr-autocomplete.nr-autocomplete-default .nr-autocomplete-placeholder,.nr-widget-state-teaser .nr-autocomplete.nr-autocomplete-default .nr-autocomplete-placeholder{margin:8px 35px 8px 10px;font-size:16px}\n.nr-widget-state-minified .nr-autocomplete-rtl.nr-autocomplete-default .nr-autocomplete-placeholder,.nr-widget-state-teaser .nr-autocomplete-rtl.nr-autocomplete-default .nr-autocomplete-placeholder{margin:8px 10px 8px 35px}\n#floatButtonsWrapper{position:absolute;width:auto;padding:0 6px;top:0;left:0}\n#floatButtonsWrapper i.nr-svg-icon{width:20px;height:20px}#floatButtonsWrapper a{display:inline-block;overflow:hidden;border-bottom:0;padding:8px;margin:7px -10px 0 0;width:20px;height:20px;float:left}\n#searchContainerWrapper{background-color:#fff;height:34px;border-bottom:solid 1px #ccc;text-align:left}\n#searchContainer{left:0;right:0;height:31px;line-height:31px}#searchTextboxContainer{left:0;bottom:3px;right:0}\n#txtSearch{color:#4a4949;width:90%;padding:4px 0;font-size:15px;margin-top:1px;margin-left:12px;height:20px}\nDIV.searchAnim{margin:5px 5px 0}@media screen and (-webkit-min-device-pixel-ratio:0){::i-block-chrome,#txtSearch.initialText{font-style:normal}\n}.nanoRepMP_likeIcon{margin-top:0;background-position:0 -243px}.nanoRepMP_likeIconCurrent{background-position:0 -265px}\n.nanoRepMP_likeIcon.noCount{padding-top:0;margin-top:5px;margin-bottom:5px;height:20px}\n.nanoRepMP_likeIcon SPAN{background-color:#fff;width:18px;height:13px;line-height:12px;display:block;text-align:center;font-size:10px}\n.nanoRepMP_likeIcon.noCount SPAN{display:none}.answerTable.faq .titleText h3{color:#444;font-size:15px;padding:0}\n#contentArea{width:100%}#contentAreaWrapper{color:#5F6061;width:auto;background-color:#eee}\n@-moz-document url-prefix(http://),url-prefix(https://){scrollbar{-moz-appearance:none!important;background:#ccc!important}\nthumb,scrollbarbutton{-moz-appearance:none!important;background-color:#fff!important}\nscrollbar[orient=\"vertical\"]{min-width:8px!important}\n}#contentAreaWrapper::-webkit-scrollbar-track,#phoneNumberOverlay div.phoneDetails::-webkit-scrollbar-track{background-color:#eaeaea}\n#contentAreaWrapper::-webkit-scrollbar-thumb,#phoneNumberOverlay div.phoneDetails::-webkit-scrollbar-thumb{background-color:#cbcbcb;border:0}\n#contentAreaWrapper::-webkit-scrollbar-thumb:hover,#phoneNumberOverlay div.phoneDetails::-webkit-scrollbar-thumb:hover{background-color:#cbcbcb}\n#contentAreaWrapper::-webkit-scrollbar,#phoneNumberOverlay div.phoneDetails::-webkit-scrollbar{width:5px}\n#contentAreaWrapper::-webkit-scrollbar-button:vertical,#phoneNumberOverlay div.phoneDetails::-webkit-scrollbar-button:vertical{height:0;width:0;background:#eaeaea}\n#answerPane{margin:0;padding:5px}.answerTable{padding:8px;background-color:#fff;-moz-border-radius:4px 4px 4px 4px;-webkit-border-radius:4px 4px 4px 4px;border-radius:4px 4px 4px 4px;border:solid 1px #e1e1e1;margin-bottom:7px;line-height:22px}\n.answerTable .answerBody{*padding:0 8px 8px}.answerTable .TRanswerOnMouseout,.answerTable .TRanswerOnMouseover{*padding:8px 8px 0}\nA.thumbUp{background-position:3px -243px}A.thumbUpApplied{background-position:3px -265px}\n.noActionBarIcon{line-height:30px;padding-left:5px}#resultsHint{color:#b5b5b5}\n.answerIcon{width:23px}.answerIcon .likes{float:left;width:100%;text-align:center}\nA.translationIcon{float:right}.answerTitle,.answerTitle h3{color:#000;font-size:16px;font-weight:400}\n.answerTitle h3{padding-bottom:14px}.answerBody{font-size:14px;color:#666}\n.answerBody p{margin-top:0}.noResults{font-size:13px;padding-left:7px;padding-right:7px}\n.faqTitle,.faqTitle h2{color:#666;margin-left:8px;font-weight:normal}.faqTitle h2{margin:0}\n.answerTable.faq{margin-bottom:4px;padding:9px 0}.answerTable.faq:hover{background-color:#fff}\n.nanoRepMP_dislikeIcon{background-position:1px -286px;margin-right:10px;margin-left:0}\n.nanoRepMP_dislikeIconCurrent{background-position:1px -310px}.nanoRepMP_dislikeIconOpen{background-color:#fff;border:0;box-shadow:none;-moz-box-shadow:none}\n.answerTable.faq .titleText{font-size:15px;color:#444;position:relative;*position:inherit}\n.answerTable.faq .titleText h3{line-height:19px}.answerTable.faq .answerTitle>DIV.titleText:before{position:absolute;top:10%;bottom:6%}\n.answerTable.faq .titleText:before{width:9px;height:9px;content:'';background:#009fd4 url(/widget/skins/sprites.png?cv=8D53CFAD8B344B4) no-repeat 0 0;margin-top:auto;margin-bottom:auto;margin-left:-22px;border:solid 1px #FFF;background-clip:content-box}\n.answerTable.faq .answerTitle.expanded>DIV.titleText:before{background:#009fd4 url(/widget/skins/sprites.png?cv=8D53CFAD8B344B4) no-repeat 0 -10px;height:8px;border:solid 1px #FFF;background-clip:content-box}\n.answerTable.faq .faqText,.answerTable.faq[dir=ltr] .faqText{clear:none;float:left;margin:0 0 5px 34px}\n.answerTable.faq .answerIcon{padding-right:10px;vertical-align:middle}#actionBarWrapper{position:absolute;width:70%;color:#5F6061;background-color:#f0f0f0;border-top:solid 1px #ccc;z-index:1;font-weight:normal}\n#emailChatContainer{margin-top:1px;padding-top:4px}.actionBar A,.actionBar A:visited{color:#727070}\n.actionBar{padding-top:0;min-width:160px}#actionBarChatSurvey{padding-top:4px}\n#chatSurveyCloseButton{border-radius:3px;-moz-border-radius:3px;padding:1px 15px 3px;margin:0;background:#999;color:white;margin-right:15px}\n#chatSurveySubmitButton{border-radius:3px;-moz-border-radius:3px;padding:1px 22px 3px 20px;margin:0;background:#1899F9;color:white}\n#widgetFooterWrapper{color:#959595}#widgetFooter A,#widgetFooter A:visited,#widgetFooter A .link_nano,#widgetFooter A .link_rep{color:#959595}\n#footerNanoRepLink i{font-style:normal;font-size:10px}#footerNanoRepLink .bold{font-weight:normal;font-size:10px}\n#widgetMinimizedFooter{background-color:#009fd4;-moz-border-radius:0 0 2px 2px;-webkit-border-radius:0 0 2px 2px;border-radius:0 0 2px 2px;height:0;display:none}\n.widgetFooterDecoration{height:0}#actionBarText,#actionBarSep,#widgetTitleDecoration,#widgetFooterDecoration,.actionBarSep{display:none!important}\n.repByEmail,.repByChat,.customChat,.customLink,.repByVoice{background:0;height:30px;line-height:29px;border-right:solid 1px #ccc;padding:0 12px 0 7px;text-align:left}\n.repByEmail:before,.repByChat:before,.customChat:before,.repByVoice:before{content:'';float:left;width:20px;height:15px;background:#009fd4 url(/widget/skins/sprites.png?cv=8D53CFAD8B344B4) no-repeat 0 -340px;margin-right:4px;margin-top:6px;border:solid 1px #F0F0F0;background-clip:content-box}\n.repByChat,.customChat:before{margin-left:5px}.repByChat:before,.customChat:before{background-position:0 -359px;height:17px;margin-top:5px}\n.repByVoice:before{background-position:0 -650px;height:17px;margin-top:5px}\n#chatStatusContainer.chatStatusContainerMinimized{min-height:34px;line-height:29px}\n#closeChat{color:#5F6061;text-decoration:none}#chatInputWrapper{background-color:#F0F0F0;padding:0;height:46px}\n#chatInputContainer{border:solid 1px #D8D6D6;margin:0;padding:0}#txtEmailChat{color:#666;border:1px solid #D8D6D6}\n#btnSendChat{background-color:#009fd4;border:0;color:#fff;-moz-border-radius:3px 3px 3px 3px;-webkit-border-radius:3px 3px 3px 3px;border-radius:3px 3px 3px 3px;margin:7px 8px 0 0;padding:0 14px;font-size:15px;line-height:32px;height:32px;-webkit-appearance:none}\n#chatSuggestions{border:1px solid #D8D6D6;background:#fff;top:24px;left:0;width:83%}\n.chatSuggestionHover{background:#DCE6F4}#chatStatusContainer{background-color:#f6f6f6;border-bottom:solid 1px #e8e8e8;color:#5F6061}\n#chatStatusSystem{padding:0 5px}#chatStatusIcon{background:#009fd4 url(/widget/skins/sprites.png?cv=8D53CFAD8B344B4) no-repeat -1px -516px;width:25px;border:solid 1px #F6F6F6;background-clip:content-box;margin-top:9px}\n#txtChatInput{margin-top:2px;padding-left:8px}.chatMe{display:none}.chatAgentName{display:none}\n#chatPane{width:100%;min-height:42px}#chatPane:after{content:\" \";display:block;height:0;clear:both}\n.surveyLoading{top:36%}.quickAnswer{float:left;width:100%}#chatPane .padded,.quickAnswer .quickAnswerContainer{background-color:#fff;margin-top:10px;padding:15px;-moz-border-radius:4px 4px 4px 4px;-webkit-border-radius:4px 4px 4px 4px;border-radius:4px 4px 4px 4px;width:75%;border:solid 1px #e8e8e8}\n.quickAnswer .quickAnswerContainer{width:auto;margin-top:0}.quickAnswer .quickAnswerContainer TD.quickAnswerExpandIcon{width:16px}\n.quickAnswer TABLE{width:100%}#chatPane .padded.agent{float:left}#chatPane .padded.client{float:right}\n.quickAnswerHeading{font-style:normal;font-size:12px;color:#9f9f9f;clear:both}\n.quickAnswer .quickAnswerTitle,.quickAnswer .quickAnswerBody{color:#222;font-weight:normal;border:0;margin:0}\n.quickAnswer .quickAnswerBody{padding:0 0 0 22px}.quickAnswerExpand{background:#009fd4 url(/widget/skins/sprites.png?cv=8D53CFAD8B344B4) no-repeat 0 -10px;height:8px;width:9px;margin-top:4px;border:solid 1px #FFF;background-clip:content-box}\n.quickAnswerExpand.quickAnswerCollapsed{background-position:0 0;height:9px}\n#chatPane .chatLine{width:100%;clear:both}#chatPane .chatLine:after{clear:both;content:'';height:0;display:block}\n#chatPane .clientIcon,#chatPane .agentIcon{margin-top:12px;width:34px;float:right;height:34px;margin-top:9px;background:#009fd4 url(/widget/skins/sprites.png?cv=8D53CFAD8B344B4) no-repeat -3px -473px;margin-left:9px;display:block;overflow:hidden;border:solid 1px #EEE;background-clip:content-box}\n#chatPane .agentIcon{float:left;margin-right:10px;margin-left:0;background-position:-3px -431px;margin-top:10px}\n.quickAnswer{color:#2D3F87}.translationTooltip{border:solid 1px #c0c0c0;background-color:#f3f4f8}\n#logoInCollapsedMode{position:absolute;top:46px;right:3px;left:auto}#logoInCollapsedMode A{cursor:default;font-weight:normal;font-size:16px;text-decoration:none;font-family:Times New Roman}\n#logoInCollapsedMode a.link_nano{color:#5d8292;font-family:Times New Roman}\n#logoInCollapsedMode .link_rep{color:#476462;font-family:Times New Roman}\n#searchSuggestions{background-color:transparent;border-left:none;border-right:0;position:relative}\n.autoCompleteDiv{padding:3px 9px 3px 13px;font-size:13px}#chatPane .padded.mobile{width:70%}\n.nanoRepMP_dislikeOptions.mobile{width:250px}#mobileScrollPadding{float:left}\n.nanoRepMP_dislikeOptions.mobile table label{font-size:11px}#contentArea{box-sizing:border-box;width:auto;height:auto;margin:0;padding:7px 7px 5px}\n#contentArea:after{content:'';display:block;clear:both;height:0}\n#answerList{margin:0}#contentAreaWrapper{background:#e8e8e8;color:#3b3b3b}\n#customChatContainer{position:relative;margin:-7px;min-height:400px;display:none}\n#widgetContainer{border-radius:0;border:0}#clearQuery{display:none!important}\n#searchContainerWrapper{box-shadow:0 3px 4.75px .25px #bababa;position:relative;height:50px;z-index:9999;border:0}\n#widgetFooter{border-top:0;background:#e8e8e8!important;padding:0;height:20px!important}\n#footerNanoRepLink{background:url('data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAADEAAAAKCAQAAAC3KH75AAAABGdBTUEAALGPC/xhBQAAACBjSFJNAAB6JgAAgIQAAPoAAACA6AAAdTAAAOpgAAA6mAAAF3CculE8AAAAAmJLR0QA/4ePzL8AAAHySURBVCjPrdFdaM1xHMfx1zkOZsm2i6WVzlzY5GGyNi1DyY20mykXlAukIVwquyALay5MmGV5LIk2T+V4ykNKzcPSLjQpsTmkGbOs+c/MdlzsZFvmzvvq9/78fr/v51e/UGyXe9aZqlmNTmTYbr5Par0wUbn7Nkjz1DE9SLPZPHG13mOCCmU+yrPSfrN0qFFpAFvsFBVXWVIXiiVw02slUizwwzP9bsmz1ApvtRp0VbtSXYpFPBb2QL4cS7Q4YaNGZ8TdEXddoSJVym1y3Bv3LTFLWSiWsMs+TNbsqm5rLBCgxnxrtVrvLDK1qJKhVJFASL1U67VrsFrCA4uU+CLsvOkyvNKrQGCSJqkRxECPK2YacEMAGpSB6+Czu6LmaBAg4ZxTcoVck8AM410yRJ+obEcF6PXQ1ohhetEhN2k5xoOBpPejUzRpUZ0iyTt8EJYrQNigdCw2zoBxin0aWQGnNapw2WxV/uakW56LKVChckR+xAVP1Cu0TBbI98hty+Urj3jpS/LgB5M1WeWQ3brV2abbKz+Su22+uafMQbX6VKuW7Z1WcFGmPfbqVyeQhjZzLRTY60AoNsZjTdFjUMqf8SOJmKYj+V+j8yxffUe6LoftkKXdzxKRsRp0w5gF/NL2j/z9KO8XH1qE/X++6/B2WH8Dc/+oXwdFP/4AAAAldEVYdGRhdGU6Y3JlYXRlADIwMTYtMDYtMDFUMTI6NDA6MzIrMDA6MDBvpq64AAAAJXRFWHRkYXRlOm1vZGlmeQAyMDE2LTA2LTAxVDEyOjQwOjMyKzAwOjAwHvsWBAAAAABJRU5ErkJggg==') 4px 4px no-repeat;text-indent:-9999px;overflow:hidden;width:58px;height:15px;margin:0 3px;padding:0}\n#contentAreaWrapper .nr-customchat,#contentAreaWrapper .nr-customchat-area-overlay{position:absolute;top:0;left:0;right:0;bottom:0}\n#contentAreaWrapper .nr-customchat-area-overlay{overflow:auto}#contentAreaWrapper .nr-customchat .nr-customchat-header{height:80px;overflow:hidden}\n#contentAreaWrapper .nr-customchat .nr-customchat-log{min-height:0;max-height:none;padding-top:5px;padding-bottom:10px;position:absolute;top:80px;left:0;right:0;bottom:51px}\n#contentAreaWrapper .nr-customchat.nr-customchat-system-message-visible .nr-customchat-log{top:100px}\n#contentAreaWrapper .nr-customchat .nr-customchat-input{position:absolute;bottom:0;left:0;right:0}\n#contentAreaTitle{background:#faa;height:60px}.nr-faq-area .nr-answering-list{margin:0}\n.nr-faq-section{padding:30px 0 0}.nr-faq-section>h2{color:#0099c8;font-size:18px;font-weight:400;margin:0 11px 12px}\n.nr-answering-list-empty+#faqList .nr-faq-section:first-child{padding-top:23px}\n.nr-autocomplete.nr-autocomplete-default .nr-autocomplete-area{border:0;height:50px}\n.nr-autocomplete.nr-autocomplete-default .nr-autocomplete-buttons{line-height:50px}\n.nr-autocomplete.nr-autocomplete-default .nr-autocomplete-placeholder{font-weight:400;font-size:16px;line-height:20px;margin:16px 18px}\n.nr-autocomplete.nr-autocomplete-default .nr-autocomplete-input{font-weight:300;font-size:16px;line-height:19px;padding-top:16px;padding-bottom:15px}\n.nr-autocomplete.nr-autocomplete-default .nr-autocomplete-drop{box-shadow:0 3px 4.75px .25px #dfdfdf;border-color:#eaeaea;border-width:1px 0 0;margin:-1px 0 0}\n.nr-autocomplete.nr-autocomplete-default .nr-autocomplete-drop li{padding:10px 18px}\n.nr-autocomplete.nr-autocomplete-default .nr-autocomplete-drop span{font-size:16px;font-weight:300}\n.nr-autocomplete.nr-autocomplete-default .nr-autocomplete-drop span b{font-weight:500}\n.nr-customchat-entry-answer{margin:15px 0}.nr-customchat-entry-answer .nr-sharing,.nr-customchat-entry-answer .nr-answering-answer-footer{display:none!important}\n.nr-customchat-entry-answer .nr-answering-answer-toggle-icon{margin-top:18px}\n.nr-customchat-input .nr-autocomplete{display:block;margin:0 32px 0 0}.noResults{font-size:14px;padding:14px 16px 7px}\n.backLink{font-size:14px;padding:0 3px 6px;cursor:pointer;text-decoration:none}\n.nr-answering-list[nr-no-results] .nr-answering-answer,.nr-answering-list[nr-no-results][data-hover-accordion] .nr-answering-answer:first-child,.nr-answering-list[nr-no-results] .nr-answering-answer-header,.nr-answering-list[nr-no-results] .nr-answering-answer-body{box-shadow:none!important;background:none!important}\n.nr-answering-list[nr-no-results] .nr-answering-answer-footer,.nr-answering-list[nr-no-results] .nr-answering-answer-bottom-menu{box-shadow:none!important;height:auto}\n.nr-answering-list[nr-no-results] .nr-answering-answer-footer{box-shadow:0 -4px 5px 0 rgba(0,0,0,0.03)!important}\n.nr-answering-list[nr-no-results] .nr-answering-answer-title,.nr-answering-list[nr-no-results][data-hover-accordion] .nr-answering-answer-open .nr-answering-answer-title{max-width:none;cursor:default;padding:0;margin:0;height:auto;line-height:normal}\n.nr-answering-list[nr-no-results] .nr-answering-answer-title-text{color:#3b3b3b!important}\n.nr-answering-list[nr-no-results] .nr-answering-answer-header{padding:19px 0 15px}\n.nr-answering-list[nr-no-results] .nr-answering-answer-buttons-wrapper,.nr-answering-list[nr-no-results] .nr-answering-answer-body *{display:none}\n.nr-answering-list[nr-no-results] .nr-channeling-actionbar{padding:0;width:100%}\n.nr-answering-list[nr-no-results] .nr-channeling-actionbar{background:#fff!important}\n.nr-answering-list[nr-no-results] .nr-channeling-actionbar:before{content:'';position:absolute;background:#fff;top:0;left:0;right:0;bottom:0}\n.nr-answering-list[nr-no-results] .nr-channeling-actionbar-buttons{margin:0 auto}\n#searchContainer{display:none}#searchContainerWrapper,#searchTextboxContainer,#searchTextboxContainer{position:relative;height:auto;top:auto;bottom:auto}\n#contentArea>*{transition:opacity .25s ease;opacity:1}.nr-search-active #contentArea>*,.nr-suggestions-visible #contentArea>*{opacity:0}\n#persistentBarContainer{margin-top:10px;position:relative;z-index:1}#persistentBarContainer .nr-answering-answer .nr-channeling-actionbar{float:none}\n#persistentBarContainer .nr-answering-answer{border:0;margin-bottom:0}#persistentBarContainer .nr-answering-answer-form-container{display:block}\n#persistentBarContainer [channeling-embed-active=\"phone\"] .nr-channeling-title{padding:5px 10px}\n.nr-search-active #contentArea>#persistentBarContainer,.nr-suggestions-visible #contentArea>#persistentBarContainer{display:block;opacity:1}\n[nr-answering-expanded-mode] ~ #persistentBarContainer,[nr-no-results] ~ #persistentBarContainer{display:none!important}\n.nr-answering-list-not-empty ~ #persistentBarContainer{margin-top:-55px}.side-widget .nr-answering-list-not-empty ~ #persistentBarContainer{margin-top:-82px}\n.nr-suggestions-visible #contentArea *{display:none}#translationSwitcher{border-top:1px solid #e8e8e8;margin:-7px -7px 7px;position:relative;display:none;z-index:9999}\n#chatInviteContainer{display:none;overflow:hidden;cursor:pointer;padding:0 0 7px;margin:0}\n#customerLogo,#customerBrandingText{display:none!important}.nr-feedback-survey{border:solid #eaeaea;color:#575656;text-align:center;border-width:0 1px;margin:0 -1px 0;padding-top:2px;height:53px}\n.nr-feedback-survey-btn{line-height:20px;width:70px;padding:0}.nr-feedback-survey-title{margin:0}\n#contextBar{overflow:hidden;margin:-6px -7px 0;padding:0 0 7px;position:relative;z-index:9999}\n#contextBar .nr-context-bar{padding:6px 11px}.nr-answering-answer-overflow-wrapper.nr-answer-no-meta{min-height:19px}\n.nr-answering-answer-overflow-wrapper.nr-answer-has-meta{min-height:38px}",
    "faqData": [
        {
            "title": "Top asked questions:",
            "behavior": 7,
            "data": [
                {
                    "id": 0,
                    "data": [
                        {
                            "label": "Nanorep API overview",
                            "data": 110,
                            "objectId": "1009692792",
                            "count": 0,
                            "percent": 8.2,
                            "likes": 4,
                            "titleAndBodyHash": 1633633178,
                            "visibility": 511
                        },
                        {
                            "label": "What are Nanorep Contextual Answers?",
                            "data": 83,
                            "objectId": "1009690072",
                            "count": 0,
                            "percent": 6.18,
                            "likes": 7,
                            "titleAndBodyHash": -1849707102,
                            "visibility": 511
                        },
                        {
                            "label": "How to define an article's context?",
                            "data": 39,
                            "objectId": "1009693312",
                            "count": 0,
                            "percent": 2.91,
                            "likes": 11,
                            "titleAndBodyHash": -1578856492,
                            "visibility": 511
                        },
                        {
                            "label": "What widgets do you provide and how can I add them to my website?",
                            "data": 33,
                            "objectId": "1009688322",
                            "count": 0,
                            "percent": 2.46,
                            "likes": 0,
                            "titleAndBodyHash": -533856940,
                            "visibility": 511
                        },
                        {
                            "label": "What is the floating Widget?",
                            "data": 29,
                            "objectId": "1009688312",
                            "count": 0,
                            "percent": 2.16,
                            "likes": 0,
                            "titleAndBodyHash": -425174063,
                            "visibility": 767
                        },
                        {
                            "label": "Submit a request to install SSL certificate",
                            "data": 27,
                            "objectId": "1009693272",
                            "count": 0,
                            "percent": 2.01,
                            "likes": 1,
                            "titleAndBodyHash": 45650164,
                            "visibility": 511
                        },
                        {
                            "label": "Technical Preparations to implement a support center",
                            "data": 27,
                            "objectId": "1009690792",
                            "count": 0,
                            "percent": 2.01,
                            "likes": 2,
                            "titleAndBodyHash": 1215670594,
                            "visibility": 511
                        },
                        {
                            "label": "How do I integrate any Chat Provider?",
                            "data": 25,
                            "objectId": "1009692532",
                            "count": 0,
                            "percent": 1.86,
                            "likes": 2,
                            "titleAndBodyHash": 1662795217,
                            "visibility": 511
                        },
                        {
                            "label": "Nanorep mobile SDK",
                            "data": 25,
                            "objectId": "1009687422",
                            "count": 0,
                            "percent": 1.86,
                            "likes": 0,
                            "titleAndBodyHash": -470227327,
                            "visibility": 511
                        },
                        {
                            "label": "Nanorep's Getting Started Setup Guide",
                            "data": 22,
                            "objectId": "1009693132",
                            "count": 0,
                            "percent": 1.64,
                            "likes": 0,
                            "titleAndBodyHash": 912265398,
                            "visibility": 511
                        }
                    ]
                }
            ]
        }
    ],
    "contextAttributes": {
        "Account": [
            "account"
        ]
    }
}
```
