<template>
    <default-field
        :field="currentField"
        :errors="errors"
        :full-width-content="true"
        :show-help-text="showHelpText"
    >
        <template #field>
            <div style="position: relative; top: 0; left: 0">
                <div
                    v-show="!currentField.readonly"
                    class="w-full bg-gray-100 rounded overflow-break dark:bg-gray-700"
                    style="z-index: 10; position: sticky; top: 0; left: 0"
                >
                    <div class="p-1">
                        <div
                            v-for="button in buttons"
                            :key="'button-' + button"
                            :class="{
                                'inline-block': button != 'br',
                            }"
                        >
                            <template v-if="button == '|'">
                                <button
                                    class="w-[1px] h-6 relative top-2 mx-1 bg-gray-400"
                                ></button>
                            </template>

                            <template v-else-if="button == 'br'"> </template>

                            <template v-else-if="button == 'heading'">
                                <heading-buttons
                                    :headingLevels="headingLevels"
                                    :mode="mode"
                                    :editor="editor"
                                >
                                </heading-buttons>
                            </template>

                            <template v-else-if="button == 'link'">
                                <link-button
                                    :editor="editor"
                                    :button="button"
                                    :field="currentField"
                                    :mode="mode"
                                    :fileDisk="fileDisk"
                                    :filePath="filePath"
                                >
                                </link-button>
                            </template>

                            <template v-else-if="button == 'image'">
                                <image-button
                                    ref="imageButton"
                                    :editor="editor"
                                    :button="button"
                                    :field="currentField"
                                    :mode="mode"
                                    :imageDisk="imageDisk"
                                    :imagePath="imagePath"
                                >
                                </image-button>
                            </template>

                            <template v-else-if="button == 'placeholderBlock'">
                                <placeholder-block-button
                                    :editor="editor"
                                    :button="button"
                                    :field="currentField"
                                    :mode="mode"
                                >
                                </placeholder-block-button>
                            </template>

                            <template v-else-if="button == 'contentBlock'">
                                <content-block-button
                                    :editor="editor"
                                    :button="button"
                                    :field="currentField"
                                    :mode="mode"
                                    :imageDisk="imageDisk"
                                    :imagePath="imagePath"
                                >
                                </content-block-button>
                            </template>

                            <template v-else-if="button == 'textAlign'">
                                <text-align-buttons
                                    :editor="editor"
                                    :mode="mode"
                                    :alignments="alignments"
                                    :alignElements="alignElements"
                                    :defaultAlignment="defaultAlignment"
                                >
                                </text-align-buttons>
                            </template>

                            <template v-else-if="button == 'rtl'">
                                <rtl-button :editor="editor" :mode="mode">
                                </rtl-button>
                            </template>

                            <template v-else-if="button == 'history'">
                                <history-buttons :editor="editor" :mode="mode">
                                </history-buttons>
                            </template>

                            <template v-else-if="button == 'editHtml'">
                                <base-button
                                    :isActive="mode == 'html'"
                                    :clickMethod="switchMode"
                                    :icon="['fas', 'file-code']"
                                    :title="__('edit html')"
                                >
                                </base-button>
                            </template>

                            <template v-else-if="button == 'color'">
                                <color-button
                                    :editor="editor"
                                    :colors="colors"
                                    mode="color"
                                >
                                </color-button>
                            </template>

                            <template v-else-if="button == 'backgroundColor'">
                                <color-button
                                    :editor="editor"
                                    :colors="backgroundColors"
                                    mode="backgroundColor"
                                >
                                </color-button>
                            </template>

                            <template v-else-if="button == 'tableAlternative'">
                                <table-button
                                    :editor="editor"
                                    :table-cell-background-colors="
                                        tableCellBackgroundColors
                                    "
                                    :table-cell-border-colors="
                                        tableCellBorderColors
                                    "
                                ></table-button>
                            </template>

                            <template v-else>
                                <normal-button
                                    :editor="editor"
                                    :button="button"
                                    :mode="mode"
                                >
                                </normal-button>
                            </template>
                        </div>
                    </div>

                    <div
                        class="flex items-center rounded"
                        style="z-index: 10"
                        v-if="tableIsActive"
                    >
                        <table-buttons :editor="editor"> </table-buttons>
                    </div>
                </div>

                <div
                    class="w-full pt-2 pb-2 mt-3 nova-tiptap-editor form-input form-input-bordered"
                    :class="frontPreviewClasses"
                    :style="cssProps"
                    v-show="mode == 'editor'"
                >
                    <editor-content :editor="editor" />
                </div>

                <div class="w-full px-0 mt-3" v-show="mode == 'html'">
                    <edit-html :theme="htmlTheme" v-model="htmlModeValue" />
                </div>

                <toc-preview
                    v-if="currentField.tocPreview"
                    :editor="editor"
                    :visible="mode == 'editor'"
                ></toc-preview>
            </div>
        </template>
    </default-field>
</template>

<script>
    import { Editor, EditorContent, VueNodeViewRenderer } from "@tiptap/vue-3";

    import Text from "@tiptap/extension-text";

    import Blockquote from "@tiptap/extension-blockquote";
    import Bold from "@tiptap/extension-bold";
    import BulletList from "@tiptap/extension-bullet-list";
    import Code from "@tiptap/extension-code";
    import CodeBlock from "@tiptap/extension-code-block";
    import CodeBlockLowlight from "@tiptap/extension-code-block-lowlight";
    import Highlight from "@tiptap/extension-highlight";
    import HorizontalRule from "@tiptap/extension-horizontal-rule";
    import Italic from "@tiptap/extension-italic";
    import withoutBlockWrappers from "../extensions/InlineMarkGuard.js";
    import Link from "@tiptap/extension-link";
    import ListItem from "@tiptap/extension-list-item";
    import OrderedList from "@tiptap/extension-ordered-list";
    import Strike from "@tiptap/extension-strike";
    import Subscript from "@tiptap/extension-subscript";
    import Superscript from "@tiptap/extension-superscript";
    import TextStyle from "@tiptap/extension-text-style";
    import Underline from "@tiptap/extension-underline";
    import { Color } from "@tiptap/extension-color";

    import Heading from "@tiptap/extension-heading";
    import TextAlign from "@tiptap/extension-text-align";
    import History from "@tiptap/extension-history";
    import Document from "@tiptap/extension-document";

    import Table from "@tiptap/extension-table";
    import TableRow from "@tiptap/extension-table-row";
    import TableCell from "../extensions/TableCell";
    import TableHeader from "@tiptap/extension-table-header";

    import Paragraph from "@tiptap/extension-paragraph";
    import HardBreak from "@tiptap/extension-hard-break";
    import Placeholder from "@tiptap/extension-placeholder";

    import Dropcursor from "@tiptap/extension-dropcursor";
    import ImageResize, { Figure, Figcaption } from "tiptap-extension-resize-image";

    import LinkButton from "./buttons/LinkButton";
    import NormalButton from "./buttons/NormalButton";
    import HeadingButtons from "./buttons/HeadingButtons";
    import TableButtons from "./buttons/TableButtons";
    import TextAlignButtons from "./buttons/TextAlignButtons";
    import RtlButton from "./buttons/RtlButton";
    import HistoryButtons from "./buttons/HistoryButtons";
    import ImageButton from "./buttons/ImageButton";
    import PlaceholderBlockButton from "./buttons/PlaceholderBlockButton";
    import ContentBlockButton from "./buttons/ContentBlockButton";
    import BaseButton from "./buttons/BaseButton.vue";
    import ColorButton from "./buttons/ColorButton.vue";
    import TableButton from "./buttons/TableButton.vue";

    import CodeBlockComponent from "./CodeBlockComponent";
    import EditHtml from "./EditHtml";
    import TocPreview from "./TocPreview";

    import Gapcursor from "@tiptap/extension-gapcursor";

    import { lowlight } from "lowlight";
    import pretty from "pretty";

    import buttonHovers from "../mixins/buttonHovers";
    import contentSanitizer from "../mixins/contentSanitizer";

    import { DependentFormField, HandlesValidationErrors } from "laravel-nova";

    // Marqueur de debug : vérifier en console que le bundle chargé est le bon
    window.__novaTiptapVersion = "5.8.27";

    import PlaceholderBlockExtension from "../extensions/PlaceholderBlockExtension.js";
    import VideoContentBlockExtension from "./content-blocks/VideoContentBlockExtension.js";
    import GalleryContentBlockExtension from "./content-blocks/GalleryContentBlockExtension.js";
    import WidgetContentBlockExtension from "./content-blocks/WidgetContentBlockExtension.js";
    import BackgroundColorExtension from "../extensions/BackgroundColor.js";
    import InfoExtension from "../extensions/InfoExtension.js";
    import LeadExtension from "../extensions/LeadExtension.js";
    import IframeExtension from "../extensions/IframeExtension.js";

    export default {
        mixins: [
            DependentFormField,
            HandlesValidationErrors,
            buttonHovers,
            contentSanitizer,
        ],

        props: ["resourceName", "resourceId", "field"],

        components: {
            TableButton,
            ColorButton,
            EditorContent,
            LinkButton,
            NormalButton,
            HeadingButtons,
            TableButtons,
            TextAlignButtons,
            RtlButton,
            HistoryButtons,
            ImageButton,
            PlaceholderBlockButton,
            ContentBlockButton,
            EditHtml,
            BaseButton,
            TocPreview,
        },

        data() {
            return {
                editor: null,
                mode: "editor",
                htmlModeValue: "",
                placeholder: "",
                imageDisk: "",
                imagePath: "",
                fileDisk: "",
                filePath: "",
                initialFieldValue: null,
                defaultColors: [
                    "#000000",
                    "#ff133b",
                    "#0000ff",
                    "#008000",
                    "#ffff00",
                    "#ffa500",
                ],
            };
        },

        watch: {
            htmlModeValue: function (val) {
                this.editor.commands.setContent(val);
                this.updateValue(this.editor.getHTML());
            },
            "currentField.readonly": function (val) {
                if (this.editor) {
                    this.editor.setEditable(!val);
                }
            },
        },

        computed: {
            contentWithTrailingParagraph() {
                let sanitizedValue = this.sanitizeTiptapContent(this.value);

                if (
                    _.isString(sanitizedValue) &&
                    _.endsWith(_.trim(sanitizedValue), "content-block>")
                ) {
                    return sanitizedValue + "<p></p>";
                }

                return sanitizedValue;
            },
            buttons() {
                let tmpButtons = this.currentField.buttons
                    ? this.currentField.buttons
                    : ["bold", "italic"];

                return _.map(tmpButtons, function (button) {
                    return button == "|" || button == "br"
                        ? button
                        : _.camelCase(button);
                });
            },

            headingLevels() {
                return this.currentField.headingLevels
                    ? this.currentField.headingLevels
                    : [1, 2, 3];
            },

            colors() {
                return this.currentField.colors
                    ? this.currentField.colors
                    : this.defaultColors;
            },

            backgroundColors() {
                return this.currentField.backgroundColors
                    ? this.currentField.backgroundColors
                    : this.defaultColors;
            },

            tableCellBackgroundColors() {
                return this.currentField.tableCellBackgroundColors
                    ? this.currentField.tableCellBackgroundColors
                    : this.defaultColors;
            },

            tableCellBorderColors() {
                return this.currentField.tableCellBorderColors
                    ? this.currentField.tableCellBorderColors
                    : this.defaultColors;
            },

            alignments() {
                return this.currentField.alignments
                    ? this.currentField.alignments
                    : ["start", "center", "end", "justify"];
            },

            tableIsActive() {
                if (this.buttons.indexOf("table") > -1) {
                    return this.editor ? this.editor.isActive("table") : false;
                }
                return false;
            },

            alignElements() {
                return this.currentField.alignElements
                    ? this.currentField.alignElements
                    : ["heading", "paragraph"];
            },

            defaultAlignment() {
                return this.currentField.defaultAlignment
                    ? this.currentField.defaultAlignment
                    : null;
            },

            cssProps() {
                return {
                    "--text-align": this.defaultAlignment || "left",
                    ...(this.frontPreview?.cssVars || {}),
                };
            },

            // Meta `frontPreview` (App\Nova\Fields\Tiptap) : classe thème +
            // CSS vars du domaine + fonts, pour un rendu « comme le front »
            // (styles : public/css/tiptap-theme-preview.css, repo app)
            frontPreview() {
                return this.currentField.frontPreview || null;
            },

            frontPreviewClasses() {
                return this.frontPreview
                    ? ["tiptap-front-preview", this.frontPreview.themeClass]
                    : [];
            },

            htmlTheme() {
                return this.currentField.htmlTheme
                    ? this.currentField.htmlTheme
                    : "";
            },

            saveAsJson() {
                return this.currentField.saveAsJson
                    ? this.currentField.saveAsJson
                    : false;
            },
        },

        methods: {
            updateValue(value) {
                this.value = this.sanitizeTiptapContent(value);
            },

            switchMode() {
                if (this.mode == "html") {
                    this.editor.commands.setContent(this.htmlModeValue);
                    this.updateValue(this.editor.getHTML());
                    this.mode = "editor";
                } else {
                    this.htmlModeValue = pretty(this.editor.getHTML());
                    this.mode = "html";
                }
            },

            onSyncedField() {
                if (this.editor) {
                    this.editor.setOptions({
                        editable: !this.currentField.readonly,
                    });
                }
                if (!this.initialFieldValue) {
                    this.htmlModeValue = this.value;
                }
            },
        },

        mounted() {
            (this.frontPreview?.fontCssUrls || []).forEach((href) => {
                if (!document.querySelector(`link[data-tiptap-font][href="${href}"]`)) {
                    const link = document.createElement("link");
                    link.rel = "stylesheet";
                    link.href = href;
                    link.setAttribute("data-tiptap-font", "1");
                    document.head.appendChild(link);
                }
            });

            this.placeholder = this.currentField.placeholder
                ? this.currentField.placeholder
                : this.currentField.extraAttributes
                ? this.currentField.extraAttributes.placeholder
                : "";

            if (
                this.currentField.imageSettings &&
                this.currentField.imageSettings.path
            ) {
                this.imagePath = this.currentField.imageSettings.path;
            }
            if (
                this.currentField.imageSettings &&
                this.currentField.imageSettings.disk
            ) {
                this.imageDisk = this.currentField.imageSettings.disk;
            }
            if (
                this.currentField.fileSettings &&
                this.currentField.fileSettings.path
            ) {
                this.filePath = this.currentField.fileSettings.path;
            }
            if (
                this.currentField.fileSettings &&
                this.currentField.fileSettings.disk
            ) {
                this.fileDisk = this.currentField.fileSettings.disk;
            }

            let extensions = [
                Document,
                Bold.extend({
                    parseHTML() {
                        return withoutBlockWrappers(this.parent?.() ?? []);
                    },
                }),
                Code,
                Italic.extend({
                    parseHTML() {
                        return withoutBlockWrappers(this.parent?.() ?? []);
                    },
                }),
                Highlight,
                PlaceholderBlockExtension.extend({
                    addAttributes() {
                        return {
                            ...this.parent?.(),
                            "data-key": {
                                default: "bogus",
                            },
                        };
                    },
                }),
                VideoContentBlockExtension,
                GalleryContentBlockExtension,
                WidgetContentBlockExtension.configure({
                    productSearchUrl: this.field.productSearchUrl || null,
                    productSearchPostId: this.field.productSearchPostId || null,
                }),
                Link.extend({
                    addAttributes() {
                        return {
                            ...this.parent?.(),
                            "tt-mode": {
                                default: "url",
                            },
                            class: String,
                            rel: String,
                            title: String,
                            download: String,
                            // Lien produit : id d'un produit du catalogue, rendu en lien affilié par l'app
                            "data-product-link": {
                                default: null,
                            },
                            obf: {
                                default: null,
                                // Liens historiques stockés avec l'attribut sans valeur (<a obf>) :
                                // getAttribute renvoie "" (falsy) — normaliser la présence en "1"
                                parseHTML: (element) =>
                                    element.hasAttribute("obf") ? "1" : null,
                            },
                        };
                    },
                }),
                Strike,
                TextStyle,
                Color,
                BackgroundColorExtension,
                Underline,
                Subscript,
                Superscript,

                Heading.configure({
                    levels: this.headingLevels,
                }).extend({
                    addAttributes() {
                        return {
                            ...this.parent?.(),
                            dir: String,
                        };
                    },
                }),
                Blockquote.extend({
                    addAttributes() {
                        return {
                            ...this.parent?.(),
                            dir: String,
                        };
                    },
                }),
                InfoExtension.extend({
                    addAttributes() {
                        return {
                            ...this.parent?.(),
                            dir: String,
                        };
                    },
                }),
                LeadExtension,
                BulletList.extend({
                    addAttributes() {
                        return {
                            ...this.parent?.(),
                            dir: String,
                        };
                    },
                }),
                HorizontalRule,
                ListItem,
                OrderedList.extend({
                    addAttributes() {
                        return {
                            ...this.parent?.(),
                            dir: String,
                        };
                    },
                }),
                HardBreak,
                Paragraph.extend({
                    addAttributes() {
                        return {
                            ...this.parent?.(),
                            dir: String,
                            data: String,
                        };
                    },
                }),
                Table.configure({
                    resizable: true,
                }),
                TableRow,
                TableCell,
                TableHeader,
                TextAlign.configure({
                    types: this.alignElements,
                    alignments: this.alignments,
                    defaultAlignment: this.defaultAlignment,
                }),
                History,
                Text,
                Gapcursor,
                Placeholder.configure({
                    placeholder: this.placeholder,
                }),
                ImageResize.extend({
                    // Une image dans une <figure> SANS légende (format des anciens articles) n'était parsée ni par
                    // imageResize (« img[src]:not(figure img) ») ni par Figure (« figure:has(img):has(figcaption) ») :
                    // elle disparaissait au chargement. Seules les figures légendées restent au node Figure.
                    parseHTML() {
                        return [{ tag: "img[src]:not(figure:has(figcaption) img)" }];
                    },
                    addAttributes() {
                        return {
                            ...this.parent?.(),
                            containerStyle: {
                                default: null,
                                parseHTML: (element) => {
                                    const containerStyle = element.getAttribute('containerstyle');
                                    if (containerStyle) return containerStyle;

                                    const width = element.getAttribute('width');
                                    let result = width
                                        ? `width: ${width}px; height: auto; cursor: pointer;`
                                        : (element.style.cssText || null);

                                    const style = element.getAttribute('style') || '';
                                    const marginMatch = style.match(/margin:\s*([^;]+)/);
                                    if (result && marginMatch) {
                                        result += ` margin: ${marginMatch[1].trim()};`;
                                    }

                                    return result;
                                },
                            },
                            "tt-mode": {
                                default: "file",
                                renderHTML: () => ({}),
                            },
                            // Lien autour de l'image (<a href><img></a>) : lu sur l'ancêtre, réécrit par renderHTML.
                            "tt-link-url": {
                                default: "",
                                parseHTML: (element) => element.closest("a")?.getAttribute("href") || "",
                                renderHTML: () => ({}),
                            },
                            "tt-link-target": {
                                default: "",
                                parseHTML: (element) => element.closest("a")?.getAttribute("target") || "",
                                renderHTML: () => ({}),
                            },
                            "tt-link-rel": {
                                default: "",
                                parseHTML: (element) => element.closest("a")?.getAttribute("rel") || "",
                                renderHTML: () => ({}),
                            },
                            "tt-link-mode": {
                                default: "url",
                                renderHTML: () => ({}),
                            },
                            "data-caption": {
                                default: null,
                            },
                            class: String,
                            title: String,
                            alt: String,
                        };
                    },
                    renderHTML({ HTMLAttributes, node }) {
                        const { containerStyle, wrapperStyle, ...attrs } = HTMLAttributes;

                        if (containerStyle) {
                            const widthMatch = containerStyle.match(/width:\s*([0-9.]+)px/);
                            if (widthMatch) {
                                attrs.width = Math.round(parseFloat(widthMatch[1]));
                            }

                            const marginMatch = containerStyle.match(/margin:\s*([^;]+)/);
                            if (marginMatch) {
                                const margin = marginMatch[1].trim();
                                if (margin !== '0px') {
                                    attrs.style = `display: block; margin: ${margin};`;
                                }
                            }
                        }

                        const href = node.attrs["tt-link-url"];

                        if (! href) {
                            return ['img', attrs];
                        }

                        const link = { href };

                        if (node.attrs["tt-link-target"]) {
                            link.target = node.attrs["tt-link-target"];
                        }

                        if (node.attrs["tt-link-rel"]) {
                            link.rel = node.attrs["tt-link-rel"];
                        }

                        return ['a', link, ['img', attrs]];
                    },
                }),
                IframeExtension,
                Figure,
                Figcaption.configure({
                    placeholder: "Légende…",
                }),
                Dropcursor,
            ];

            if (
                this.buttons.includes("codeBlock") &&
                this.currentField.syntaxHighlighting
            ) {
                extensions.push(
                    CodeBlockLowlight.extend({
                        addNodeView() {
                            return VueNodeViewRenderer(CodeBlockComponent);
                        },
                    }).configure({
                        lowlight,
                    })
                );
            } else if (this.buttons.includes("codeBlock")) {
                extensions.push(CodeBlock);
            }

            const context = this;

            // La node view de tiptap-extension-resize-image consomme mousedown et
            // stoppe la propagation des clics : ni les hooks ProseMirror
            // (handleClickOn/handleDoubleClickOn) ni handleDOMEvents (bubble) ne
            // voient les clics sur une image. Seule la phase de CAPTURE sur la
            // racine de l'éditeur passe avant les handlers du nodeview. Détection
            // par coordonnées (posAtCoords) : fonctionne aussi quand le clic touche
            // un overlay du nodeview plutôt que l'<img> elle-même.
            // tiptap-extension-resize-image renomme le node Image en `imageResize`
            // (les bodies stockés contiennent ce type) — toujours tester les deux noms
            const isImageNode = (node) =>
                node && ["image", "imageResize"].includes(node.type.name);

            const imageNodePosFromEvent = (event) => {
                const view = context.editor?.view;

                if (!view) {
                    return null;
                }

                const coords = view.posAtCoords({
                    left: event.clientX,
                    top: event.clientY,
                });

                if (!coords) {
                    return null;
                }

                if (coords.inside >= 0 && isImageNode(view.state.doc.nodeAt(coords.inside))) {
                    return coords.inside;
                }

                const $pos = view.state.doc.resolve(coords.pos);

                if (isImageNode($pos.nodeAfter)) {
                    return coords.pos;
                }

                if (isImageNode($pos.nodeBefore)) {
                    return coords.pos - $pos.nodeBefore.nodeSize;
                }

                return null;
            };

            this.editor = new Editor({
                extensions: extensions,
                content: this.contentWithTrailingParagraph,
                editable: !this.currentField.readonly,
                onCreate() {
                    // Clic : NodeSelection (bouton toolbar en mode « Modifier
                    // image ») ; double-clic : réouverture de la modal pré-remplie
                    this.view.dom.addEventListener(
                        "click",
                        (event) => {
                            const pos = imageNodePosFromEvent(event);

                            if (pos === null) {
                                return;
                            }

                            context.editor.commands.setNodeSelection(pos);
                        },
                        true
                    );

                    this.view.dom.addEventListener(
                        "dblclick",
                        (event) => {
                            const pos = imageNodePosFromEvent(event);

                            if (pos === null) {
                                return;
                            }

                            context.editor.commands.setNodeSelection(pos);

                            const button = Array.isArray(context.$refs.imageButton)
                                ? context.$refs.imageButton[0]
                                : context.$refs.imageButton;
                            button?.showImageMenu();

                            event.preventDefault();
                        },
                        true
                    );
                    try {
                        let content = JSON.parse(context.value);
                        let sanitizedContent =
                            context.sanitizeTiptapContent(content);
                        this.commands.setContent(sanitizedContent);
                    } catch {}
                },
                onUpdate() {
                    if (context.saveAsJson) {
                        let jsonContent = this.getJSON();
                        // Sanitize each text node in the JSON content
                        const sanitizeJsonContent = (node) => {
                            if (node.type === "text" && node.text) {
                                node.text = context.sanitizeTiptapContent(
                                    node.text
                                );
                            }
                            if (node.content) {
                                node.content.forEach(sanitizeJsonContent);
                            }
                            return node;
                        };
                        jsonContent.content.forEach(sanitizeJsonContent);
                        context.updateValue(
                            JSON.stringify(jsonContent.content)
                        );
                    } else {
                        context.updateValue(this.getHTML());
                    }
                },
            });

            this.initialFieldValue = this.value;
        },

        beforeDestroy() {
            this.editor.destroy();
        },
    };
</script>

<style lang="scss">
    .nova-tiptap-editor {
        padding-bottom: 20px;
        padding-top: 20px;

        .ProseMirror-focused {
            outline: none;
        }

        img.ProseMirror-selectednode {
            outline: 3px solid var(--primary-30);
        }

        .ProseMirror {
            p.is-editor-empty:first-child::before {
                content: attr(data-placeholder);
                float: left;
                color: #ced4da;
                pointer-events: none;
                height: 0;
            }

            p,
            h1,
            h2,
            h3,
            h4,
            h5,
            h6,
            blockquote,
            div.info,
            ul,
            ol,
            table,
            pre {
                margin-top: 1em;
                line-height: 1.5em;
            }

            h1 {
                font-size: 3em;
            }
            h2 {
                font-size: 1.6em;
                font-weight: 600;
            }
            h3 {
                font-size: 1.3em;
            }
            h4 {
                text-transform: uppercase;
                font-size: 0.9em;
            }
            h5 {
                font-size: 0.9em;
            }
            h6 {
                font-size: 1.1em;
            }

            h2, h3, h4, h5, h6 {
                margin-top: 1em;
                padding-top: 0.4em;
            }

            h1,
            h2,
            h3,
            h4,
            h5,
            h6 {
                text-align: var(--text-align);
            }

            a {
                color: #0ea5e9;
                text-decoration: underline;
            }

            a[obf] {
                text-decoration-style: dotted;
                text-underline-offset: 2px;
            }

            pre {
                padding-top: 5px;
                padding-bottom: 5px;
                padding-left: 12px;
                padding-right: 12px;
                background-color: #3c4b5f;
                color: white;
                border-radius: 0.125rem;
            }

            p:first-child,
            h1:first-child,
            h2:first-child,
            h3:first-child,
            h4:first-child,
            h5:first-child,
            h6:first-child,
            blockquote:first-child,
            div.info:first-child,
            div.lead:first-child,
            ul:first-child,
            ol:first-child,
            table:first-child,
            pre:first-child {
                margin-top: 0;
            }

            blockquote {
                display: block;
                margin-top: 1rem;
                margin-bottom: 1rem;
                padding: 1rem;
                border-left: 2px solid #3b82f6;
                background-color: #f3f4f6;
                ul, p {
                    &:last-child {
                        margin-bottom: 0;
                    }
                }
            }

            div.info {
                display: block !important;
                padding: 1rem !important;
                margin-top: 1.5rem !important;
                margin-bottom: 1.5rem !important;
                border: 2px solid rgba(59, 130, 246, 0.25) !important;
                border-radius: 0.5rem !important;
                box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1) !important;
                background: none !important;
                > :first-child:is(h1, h2, h3, h4, h5, h6) {
                    margin-top: 0;
                    padding-top: 0;
                    padding-bottom: .5rem;
                    margin-bottom: .75rem;
                    border-bottom: 1px solid rgba(59, 130, 246, 0.15);
                    font-size: 1.1rem;
                }
                ul {
                    padding-left: 1.2rem;
                }
                ul, p {
                    &:last-child {
                        margin-bottom: 0;
                    }
                }
            }

            div.lead {
                font-size: 1.25rem;
                font-weight: 300;
                margin-top: 1.5em;
                margin-bottom: 1.5em;
            }

            a {
                pointer-events: none;
            }

            ul {
                padding-left: 16px;
                margin: 1em 0;

                li {
                    list-style: disc;
                }
            }

            ol {
                padding-left: 16px;
                margin: 1em 0;

                li {
                    list-style: numeric;
                }
            }

            hr {
                border-top: 1px solid #dddddd;
                margin-top: 20px;
                margin-bottom: 10px;
            }

            .tableWrapper {
                margin-top: 15px;
                overflow-x: auto;
            }

            .resize-cursor {
                cursor: ew-resize;
                cursor: col-resize;
            }

            table {
                border-collapse: collapse;
                table-layout: fixed;
                width: 100%;
                overflow: hidden;

                td,
                th {
                    min-width: 1em;
                    border: 2px solid #dddddd;
                    padding: 3px 5px;
                    vertical-align: top;
                    box-sizing: border-box;
                    position: relative;

                    > * {
                        margin-bottom: 0;
                    }
                }

                th {
                    font-weight: bold;
                    text-align: left;
                    background-color: #fafafa;
                }

                .selectedCell:after {
                    z-index: 2;
                    position: absolute;
                    content: "";
                    left: 0;
                    right: 0;
                    top: 0;
                    bottom: 0;
                    background: rgba(200, 200, 255, 0.4);
                    pointer-events: none;
                }

                .column-resize-handle {
                    position: absolute;
                    right: -2px;
                    top: 0;
                    bottom: -2px;
                    width: 4px;
                    background-color: #adf;
                    pointer-events: none;
                }
            }
        }
    }
</style>
