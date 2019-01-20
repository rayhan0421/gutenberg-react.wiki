`const { registerBlockType } = wp.blocks;
const { withSelect } = wp.data;
const {

    RichText,

    AlignmentToolbar,

    BlockControls,

    BlockAlignmentToolbar,

    InspectorControls,

} = wp.editor;

const {

    Toolbar,

    Button,

    Tooltip,

    PanelBody,

    PanelRow,

    FormToggle,

} = wp.components;
const { __ } = wp.i18n;

registerBlockType( 'my-block/latest-post-data', {
    title: 'Latest Post data',
    icon: 'megaphone',
    category: 'widgets',
    attributes: {
       
        textAlignment: {

            type: 'string',
            default: 'right',

        },

        blockAlignment: {

            type: 'string',
            default: 'right',


        },

        highContrast: {

            type: 'boolean',

            default: false,

        },

       

    },
    getEditWrapperProps( attributes ) {

        const { blockAlignment } = attributes;

        if ( 'left' === blockAlignment || 'right' === blockAlignment || 'full' === blockAlignment ) {

            return { 'data-align': blockAlignment };

        }

    },
    edit: withSelect( ( select,props ) => {
        const { attributes: { textAlignment, blockAlignment, message, highContrast },

        className, setAttributes,posts } = props;

        console.log(textAlignment);
        return {
            posts: select( 'core' ).getEntityRecords( 'postType', 'post', { per_page: 3 } )
        };
    } )( ( props ) => {
        const { attributes: { textAlignment, blockAlignment, message, highContrast },

        className, setAttributes,posts } = props;

        if ( ! posts ) {
            return "Loading...";
        }

        if ( posts && posts.length === 0 ) {
            return "No posts";
        }
     
 

    const toggleHighContrast = () => setAttributes( { highContrast: ! highContrast } );
        let post = posts[ 0 ];

        return [  <InspectorControls>

            <PanelBody

                title={ __( 'High Contrast', 'jsforwpblocks' ) }

            >

                <PanelRow>

                    <label

                        htmlFor="high-contrast-form-toggle"

                    >

                        { __( 'High Contrast', 'jsforwpblocks' ) }

                    </label>

                    <FormToggle

                        id="high-contrast-form-toggle"

                        label={ __( 'High Contrast', 'jsforwpblocks' ) }

                        checked={ highContrast }

                        onChange={ toggleHighContrast }

                    />

                </PanelRow>

            </PanelBody>

        </InspectorControls>,  
          <ul className={ className }>

          { posts.map( post => {

              return (

                  <li>

                      <a className={ className } href={ post.link }>

                          { post.title.rendered }

                      </a>

                  </li>

              );

          }) }

      </ul>
        ] ;
    } ),

    save() {
        // Rendering in PHP
        return null;
    },
} );`